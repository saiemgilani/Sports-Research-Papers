<!-- source: library/preprints/arXiv/2026/2026 - Multi-Scale Persistent Homology for Competitive Collective Systems - Brown.pdf -->
<!-- item: https://arxiv.org/abs/2612.30773 -->
<!-- authors: M. R. Brown -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-25; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Multi-Scale Persistent Homology for Competitive Collective Systems

                                                       M ULTI -S CALE P ERSISTENT H OMOLOGY FOR C OMPETITIVE
                                                                         C OLLECTIVE S YSTEMS


                                                                                                    Rowan Brown
arXiv:2612.30773v1 [physics.soc-ph] 6 Nov 2026




                                                                                                  Swansea University
                                                                                              m.r.brown@swansea.ac.uk


                                                                                                   December 21, 2026

                                                                                                      A BSTRACT
                                                          Competitive collective systems, including sports teams contesting a pitch, organise at several named
                                                          levels at once: individuals, small groups, and a system-wide envelope. Persistent homology records
                                                          connected components (H0 ) and loops (H1 ) as a distance parameter grows. On the full point cloud
                                                          those levels mix in one diagram, so a change cannot be assigned to a level. This paper asks whether
                                                          the homology can be made scale-attributable: each diagram belonging to one organisational level.
                                                          The levels are named by how many groups they contain, not by an assumed length. A cutoff sweep
                                                          then recovers those distances from the group-count curve. Hierarchical clustering at those recovered
                                                          lengths reduces the cloud to centroids, and Vietoris–Rips persistence is computed on the centroids.
                                                          On ten professional football matches (broadcast tracking at 10 Hz, positions in metres), the named
                                                          group-count targets are met at individual (2.75 m), tactical (11.75 m), and team (23.0 m). At the
                                                          team cutoff, four centroids occur in 141 of 436,648 frames (a loop needs four vertices); none of those
                                                          frames carries a loop. Loops appear at the individual level in 96.5% ± 1.5% of frames (mean bar
                                                          length 1.886 m) and at the tactical level in 18.8% ± 6.5% (mean bar length 3.411 m). On the primary
                                                          match, every finite H1 bar has a simple-cycle representative, present at birth by construction, and the
                                                          two levels carry distinct information. Applying the pipeline to another bounded competitive system
                                                          requires re-deriving the interaction lengths, which is not tested here.

                                                 Keywords Vietoris–Rips filtration · topological data analysis · spatial tracking · hierarchical clustering · team sports


                                                 1     Introduction

                                                 1.1   Background

                                                 Collective systems of agents in space are typically hierarchically organised. Starling murmurations, fish shoals, and
                                                 insect swarms, for example, show individuals, local groups, and a system-wide envelope at once [1]. Understanding
                                                 how those organisational levels interact is a standing challenge in applied mathematics, and one that high-frequency
                                                 spatial tracking data is increasingly able to inform [2].
                                                 Competitive collective systems are a subset of that class: agents distributed in a bounded domain, coordinating internally
                                                 while responding to an opponent. Examples that share this structure are autonomous vehicle fleets sharing road space,
                                                 opposing crowd flows at transport hubs, predator–prey populations in an ecosystem, and sports teams contesting pitch
                                                 or court territory.
                                                 Agents in such systems can arrange themselves in ring-like formations that enclose empty space: milling in a fish school,
                                                 a vortex in a swarm, or, in the competitive subset, encirclement of an opponent. These arrangements are important
                                                 to identify because enclosure is a distinct mode of organisation, not a change in density or alignment. A loop holds
                                                 a region of space, whether that region is an empty core or the space denied to an opponent. Conventional geometric
                                                 summaries, including convex-hull area, nearest-neighbour distance, and polarisation, capture dispersion and alignment
                                                 [1] but do not directly quantify this loop structure.

                                                                                   A PREPRINT - D ECEMBER 21, 2026


Persistent homology, a central tool of topological data analysis (TDA), records connected components (H0 ) and loops
(H1 ) as a distance parameter grows [3–7]. A filtration of simplicial complexes indexed by that parameter tracks the
birth and death of those features. Each feature is recorded as a bar: the interval from the distance at which it appears
(birth) to the distance at which it disappears (death) [8]. The length of the bar distinguishes a stable enclosure from
a fleeting coincidence of positions. The collection of bars is the persistence diagram [9]. Efficient computation via
the Vietoris–Rips filtration is due to Bauer [10]; persistence landscapes provide a functional representation for later
statistical analysis [11].
Persistent homology has recovered cavities in protein atom clouds that mark flexibility and folding [12]. It has identified
medium-range order in amorphous solids that conventional crystallography does not resolve [13]. In biological
aggregation models it has shown that distinct swarming organisations appear at different filtration values [14]. The
same single-parameter construction, applied directly to a hierarchically organised multi-agent point cloud, raises the
measurement difficulty treated in Section 1.2.

1.2   The Scale Conflation Problem

A single-parameter Vietoris–Rips filtration on the full point cloud records features at many filtration values in one
persistence diagram. Bars born at different distances therefore occupy the same object, whether they arise from local
proximity, small-group arrangement, or system-wide organisation. If that mixing is not recognised, and the diagram
is read as if the cloud had a single organisational level, features from distinct levels are treated as commensurate. A
change in the diagram then cannot be assigned to a level: it may be a local rearrangement, a change in group structure,
or a change in the system envelope, and those alternatives are not distinguished. Counts and persistence summaries
inherit the same ambiguity.
Applied studies make that mixing visible without removing it. Component and loop counts (Betti numbers) from
biological aggregation models, plotted against simulation time and filtration value, show that distinct swarming
organisations appear at different filtration values [14], and the display remains one mixed summary. A parallel
construction computes Vietoris–Rips features on multi-agent snapshots and yields a topological time series at a chosen
scale [15]. The series can detect change points, but it does not decompose the cloud by organisational level.
More general responses exist, but neither returns a scale-attributable diagram. Multiparameter persistence treats several
scales as simultaneous algebraic parameters [16]. The output is a module in several filtration parameters, not a single
persistence diagram that names an organisational level. The construction is at present computationally feasible only on
clouds far smaller, and sampled far more slowly, than a video-rate cloud of a few dozen agents. Persistent homology
of multiscale clusterings, by contrast, analyses the hierarchy produced by the clustering itself [17]. The output is a
topological summary of how partitions merge as the cutoff varies, not a diagram of loops among units at one chosen
level.
The methods above leave that mixing in place: a bar records when a loop closes, not which organisational level enclosed
it. In a competitive collective system those levels are named (individual, small group, envelope), so a superimposed
diagram cannot attribute an H1 feature to a named organisational level, or assign a change in the diagram to one level
rather than another. This paper asks whether that homology can be made scale-attributable on a competitive collective
system: each diagram belonging to one organisational level.

1.3   Contributions

Section 1.2 leaves a concrete question: whether persistent homology can be made scale-attributable on a competitive
collective system. This paper answers that question by changing the input rather than slicing bars of one diagram.
The pipeline has three steps. First, a cutoff distance δ groups nearby agents and each group is replaced by its centroid.
The reduced cloud represents one organisational level, named by how many groups it contains. The value of δ is not
assumed from the class. It is read from the group-count curve (Section 2.3). Second, Vietoris–Rips persistence is
computed on the centroids, with the filtration running to the diameter of the reduced cloud (Section 2.4). Third, each
finite H1 bar is given the 1-cycle returned by the boundary-matrix reduction, which is present at birth by construction
(Section 2.5). Neither clustering nor that extent rule is algebraically new [17, 18]; the content is that the combination
remains effective on a real, high-frequency, noisy point cloud.
We test the pipeline on football broadcast tracking: the positions of all 22 players at 10 Hz from televised professional
matches, as (x, y) coordinates in metres on a standard pitch model, for ten A-League matches from the SkillCorner
open repository (Section 2.1). Four questions organise the results, and each is answered in turn:



                                                            2

                                                                                         A PREPRINT - D ECEMBER 21, 2026


      1. Can the organisational levels be recovered from the group-count curve rather than assumed as lengths in metres
         (Section 3.1)?
      2. Does scale-attributable persistent homology then detect H1 loop structure at those levels, does each finite bar
         on the primary match have a simple-cycle representative that can be drawn in space, and how does detection
         change with the cutoff (Sections 3.2–3.4)?
      3. Where loops appear at more than one level, do those levels carry distinct rather than redundant information
         (Section 3.5)?
      4. Do the topological features track on-ball match events, as a construct-validity check only (Section 3.6)?

Spatial analysis of team sport is surveyed by Gudmundsson and Horton [19]. Network approaches include Grund [20]
and Buldú et al. [21]. Together these cover pitch-control models and network metrics on passing and collective structure.
They complement the present pipeline but do not quantify two-dimensional enclosure through persistent homology. To
our knowledge, no prior work combines cutoff-selected organisational levels with persistent homology for a competitive
collective system, or recovers the resulting regimes on high-frequency tracking across multiple independent recordings.

2     Methods
2.1   Data

The primary single-match analysis uses SkillCorner open broadcast tracking data [22], match ID 1996435 (Sydney
FC versus Adelaide United, A-League 2024/25). Positions are recorded at 10 frames per second as (x, y) coordinates
in metres on a standard football pitch model. Only frames with complete 22-player coverage are retained, which
yields 43,531 frames (approximately 72 minutes at this sampling rate). The multi-match sample comprises that match
and nine further A-League matches from the same repository. Each match contributes approximately 39,000–49,000
complete frames, and the ten matches together give 436,648 frames. SkillCorner match IDs and fixtures are listed in
Supplementary Table S1.
Consecutive complete frames share nearly the same configuration, so the full stream is not treated as a sequence of
independent snapshots. Connected-component and loop summaries are estimated on a uniform subsample instead.
Write t for the time of a complete frame in the native stream. The same operational rule is used on every match: list the
complete 22-player frames, set the stride to ⌊N/150⌋, and retain 150 frames. Write t̃ for a time retained by that rule,
and T̃ for the set of such times on one match, so |T̃ | = 150. On the primary match N = 43,531, so the stride is 290
frames (≈ 29 s). Across ten matches the sampled times give 1,500 frames.
This subsample limits temporal pseudo-replication but does not remove a second dependence: opposition couples
successive positions (competitive dependence), an inference problem not treated here. Nor can the subsample resolve
formation or dispersion of loops between samples. Event association is a construct-validity check, not a dynamical
model, and it does not use T̃ . Topology for that check is computed on every tenth complete frame (1 Hz). Supplementary
Figure S1 records the autocorrelation of those 1 Hz summaries on the primary match, as a diagnostic. The figure does
not determine the subsample T̃ .

2.2   Hierarchical clustering

On this corpus the named organisational levels of Section 1.2 (individual, small group, envelope) are instantiated as
individual, tactical, and team. Each level is named by how many groups it contains. The cutoff δ that selects it is read
from the group-count curve in Section 2.3.
Figure 1 summarises the pipeline of Sections 2.2–2.5. The pipeline is applied at the sampled times t̃ ∈ T̃ of Section 2.1.
The input is the point cloud P (t̃) = {p1 (t̃), . . . , p22 (t̃)} ⊂ R2 .
Single-linkage hierarchical clustering is applied at a cutoff distance δ > 0. It partitions P (t̃) into clusters C1 , . . . , Ck in
which every pair of points is connected by a chain of pairwise distances not exceeding δ. Each cluster is replaced by its
centroid, giving the reduced point cloud
                                             ⎧                                          ⎫
                                             ⎨             1 ∑︂                         ⎬
                                    P̃ (t̃) = c̄j : c̄j =            p, j = 1, . . . , k ,
                                             ⎩            |Cj |                         ⎭
                                                                  p∈Cj

and persistent homology is then computed on P̃ (t̃) rather than on P (t̃). Write k for the number of connected components
(clusters) after that step; at filtration zero on the centroid cloud, k = β0 = dim H0 .


                                                                3

                                                                                   A PREPRINT - D ECEMBER 21, 2026




             P(t)̃           (a)                        (b)                          (c)                           (d)


              <δ


             10 m
                                               ε1                          ε2                           εmax




      (e)                                  (f)                                                                   (g)
   death




                                          H1




                     birth                                    ε                             10 m



Figure 1: Analysis pipeline on a bounded domain (schematic geometry on a football pitch; each panel shows the step
and its output). (a) Colour-coded local groups in P (t̃) with dashed δ-disks and a representative gap < δ (Section 2.2).
(b)–(d) Vietoris–Rips on the cluster centroids P̃ (t̃) at three increasing ε up to the diameter of P̃ (t̃) (Section 2.4).
(e) Finite H1 birth–death pairs. (f) The same pairs as a barcode. (g) The 1-cycle returned by the boundary-matrix
reduction for an H1 pair (Section 2.5); grey diagonals enter at death. Figure 3 shows the cycle step on real tracking data.


Complete-linkage and Ward’s method are not used for the headline analysis. Their effect on H1 counts is examined in
Section 4.5. Team identity is withheld as an input, so the partitions are spatial rather than labelled by side.

2.3    Cutoff selection

As the cutoff lengthens, nearby agents merge and the mean number of groups falls. Each organisational level takes its
distance from the point on that curve where the group count named in Section 2.2 is reached.
A complete frame has n = 22 agents. The sweep uses every complete 22-player frame of the ten matches in
Supplementary Table S1 (436,648 frames). The grid is δ ∈ [0.25, 40.0] m at 0.25 m steps (160 points). No random
window is drawn, and epoch lengths are not mixed. Clustering is single-linkage, and team labels are unused.
Let k(δ) denote that curve: the mean group count at cutoff δ, pooled over those frames. Let P (k ≥ 4; δ) be the fraction
of frames with at least four groups. The three inversion rules are then as follows:

           • individual: largest δ with k(δ) ≥ n − 3 = 19;
           • tactical: δ minimising |k(δ) − 5|, among candidates with P (k ≥ 4; δ) ≥ 0.5;
           • team: smallest δ with k(δ) ≤ 2.

Ties take the smaller δ. Each target is a statement about the number of groups, not about distance. The individual
target n − 3 = 19 leaves most agents resolved individually. The tactical target 5 is a handful of coordinating groups.


                                                              4

                                                                                   A PREPRINT - D ECEMBER 21, 2026


The rule also requires k ≥ 4 in at least half of frames, because a Vietoris–Rips loop needs at least four vertices: three
pairwise-connected vertices span a 2-simplex as soon as the last edge enters (Remark 1). The team target 2 is at most
two spatial envelopes.
On this corpus the inversion returns 2.75 m, 11.75 m, and 23.0 m. Pooled mean group count at those cutoffs is 19.31,
5.06, and 1.98. Inverting each match separately gives 2.80 ± 0.20 m, 11.80 ± 0.35 m, and 22.98 ± 0.72 m (mean ± s.d.
across matches). Acceptance requires every match’s mean k at the pooled cutoff to lie in [15, 22], [4, 10], and [1, 2.5]
respectively. All ten matches lie inside those bands.
The curve is asymmetric. Nearby agents merge quickly, at about 1.6 groups per metre from k = 19 to 5, whereas the
remaining large between-group gaps resist merging, at about 0.27 groups per metre from 5 to 2. Because the curve
flattens, the team cutoff sits far out at 23.0 m and still returns two spatial envelopes. Team labels are withheld, so the
partition is spatial; agreement with the two sides was not tested.
Clustering-quality diagnostics (Calinski–Harabasz, silhouette, and Shannon entropy of cluster sizes) are recorded on a
deterministic 1 Hz subset (every 10th complete frame). Silhouette is omitted when k = 1; it is not coded as 0. Those
curves are alternatives, not adopted cutoffs, and are reported in Supplementary Figure S2. Figure 2 shows the estimator
and its spatial realisation. Section 3.4 reports how tactical H1 detection responds to the cutoff choice.

2.4   Filtration extent on reduced clouds

The Vietoris–Rips complex is computed in the usual way on P̃ (t̃). Each reduced cloud has at most 22 centroids, so
the full filtration is inexpensive and is run to the diameter: the maximum pairwise distance between centroids. At that
extent the complex is a full simplex, so every H1 class on this corpus is finite.
Persistence diagrams are computed with Ripser via Ripser.py [10], with coefficients in F2 . We report finite H1 bars. The
Results use three summaries of those bars. Presence is the fraction of frames with at least one finite H1 bar. Filtration
lifetime p is death minus birth: the length of a bar, in metres on the Vietoris–Rips parameter. Total persistence is the
sum of p over the finite bars in a frame. It is the Spearman input in Section 3.5. None of these summaries is a duration
in seconds, and the 150-frame subsample of Section 2.1 does not measure how long a loop lasts on the clock. The H0
counts reported in Section 3.1 are read from these diagrams at filtration zero. We cross-checked all primary-match
diagrams against GUDHI [23] and giotto-tda [24]. Birth–death pairs agreed to within numerical tolerance (10−6 m).
GUDHI is also used for the bottleneck-distance and landscape computations reported in Section 3.5.

2.5   Closed cycle identification

Each finite H1 bar is assigned the 1-cycle returned by column reduction of the Vietoris–Rips boundary matrix over F2 .
Because the filtration runs to the diameter, the complex contains every edge and every triangle on the centroid cloud.
The reduction pairs the edge that creates the class with the triangle that destroys it. The representative is the reduced
boundary of that triangle. Every edge of the cycle has length at most the birth value, and the longest edge is the creating
edge, so the cycle is present in the complex at birth. A triangle cannot represent a bar (Section 2.3). On the primary
match the representative is a simple cycle for all 403 finite bars (Section 3.3). Birth–death values from the reduction
match the Ripser diagrams to within 10−5 m; the looser tolerance relative to the GUDHI check (10−6 m) is stored
float32 precision in the Ripser diagrams.

2.6   Statistical tests

H1 detection could reflect the number of centroids rather than their arrangement. Each frame is therefore compared
against a matched null. For a frame whose clustering yields k centroids, the null holds k fixed and draws k points
uniformly from the convex hull of those same centroids. The null points therefore lie inside the observed hull; the hull
vertices are not kept. Only the arrangement is randomised. The same filtration extent (cloud diameter) is used on each
null cloud. We use 200 null replicates per frame. The reported statistic is the excess of observed over null H1 presence,
with 95% confidence intervals from bootstrap resampling over matches.
Complementarity of the two H1 levels (Section 3.5) is assessed by two frame-level tests. The Spearman rank correlation
is computed on total H1 persistence: the sum of death minus birth over all finite H1 bars in a frame. The same
correlation is also reported on loop counts, as a robustness check. Fisher’s exact test is computed on the binary
co-occurrence of H1 presence at the two levels. Both statistics carry 95% confidence intervals obtained by bootstrap
resampling over matches (1,000 resamples), with the match as the resampling unit. Bottleneck and landscape distances
between the two levels’ persistence diagrams are computed using GUDHI, as described in Section 2.4.


                                                            5

                                                                                   A PREPRINT - D ECEMBER 21, 2026


The construct-validity check in Section 3.6 uses a two-sided Wilcoxon signed-rank test of ∆ against zero. Exact
zeros are discarded before ranking (SciPy zero_method=’wilcox’). For these sample sizes the p-value is SciPy’s
asymptotic approximation (method=’auto’, SciPy 1.13.1). The individual engagement and build-up classes have no
exact zeros. The tactical classes do, and those zeros are discarded before ranking. The means include them. Topology is
evaluated on every tenth complete frame (1 Hz), not on T̃ . For each annotated event, ∆ is the change in mean total
persistence from the five 1 Hz frames immediately before the event to the five immediately after it. That window is five
seconds either side of the event; the event frame itself is excluded. Event classes are pre-specified, and the p-values are
nominal.

2.7   Software and reproducibility

All analyses were performed in Python 3.11. Persistence diagrams are computed with Ripser.py 0.6.12 [10, 25].
Bottleneck distances and landscape representations use GUDHI 3.11.0 [23]. giotto-tda 0.6.0 [24] provided indepen-
dent cross-checks. Supporting scientific Python packages match the pinned requirements.txt accompanying the
manuscript: NumPy 2.0.2, SciPy 1.13.1, pandas 2.3.2, scikit-learn 1.6.1. Analysis code, pipeline configuration, and
pinned dependencies are included with the manuscript materials. They will be released in a public repository at arXiv
posting (see Data Availability Statement).

3     Results
3.1   Connected components (H0 )

Addressing question 1, the uniform subsample reproduces the three group-count levels of Section 2.3. At filtration zero,
H0 equals the group count k by construction, so the check is that the subsample matches the full-sweep counts. Those
levels are individual (δ = 2.75 m), tactical (δ = 11.75 m), and team (δ = 23.0 m). Primary-match figures come from
the uniform 150-frame sample of match 1996435 (Section 2.1). Ten-match aggregates use the same sampling scheme
(1,500 frames in total).
At the individual level, k = 19.32 ± 2.34 (mean ± s.d.; range 10–22). At the tactical level, k = 5.04 ± 1.69 (range
2–10). At the team level, the cloud usually collapses to one or two groups: mean 1.96 ± 0.36. All 22 players lie in a
single group in 8.7% of frames, split across two in 86.7%, and across three in 4.7%.
The same three-level pattern holds in all ten matches. Grand means are individual k = 19.31 ± 0.31, tactical
k = 5.09 ± 0.38, and team k = 1.98 ± 0.06 (mean ± s.d. across matches). Every match stays within the acceptance
intervals of Section 2.3: the ten per-match means all fall inside [15, 22], [4, 10], and [1, 2.5] (Figure 2b). Figure 2
records the sweep from which those cutoffs were taken. The pooled curve is asymmetric: about 1.6 groups merge per
metre from the individual to the tactical level, but only about 0.27 per metre from the tactical to the team level, so the
two envelopes remain over a wide band of δ (Figure 2a). The spatial realisation on a single frame (Figure 2d–f) shows
the same three regimes: a mostly resolved set of agents at 2.75 m, a handful of coordinating groups at 11.75 m, and two
spatial envelopes at 23.0 m (topological components; agreement with the two sides was not tested).

3.2   H1 loop detection

Addressing question 2, scale-attributable homology detects loop structure at two of the three recovered levels. On
the primary match, the pipeline detects 403 H1 loops across 150 uniformly sampled frames (Table 1). Loops at the
individual level are frequent. They appear in 144 of 150 frames (96.0%), at a mean rate of 2.52 per frame, with short
filtration lifetime (p̄ = 1.931 ± 1.735 m). Loops at the tactical level are rarer: 23 frames (15.3%), mean rate 0.17 per
frame, with longer filtration lifetime (p̄ = 3.778 ± 2.723 m, maximum 10.771 m). Loops at the team level never occur
(H1 = 0 across all 1,500 frames in the ten-match sample).
Table 1 collects these statistics in compact form. F denotes presence: the fraction of frames with at least one loop;
L/f, the mean loop count per frame; p̄, mean filtration lifetime (death minus birth over loops, in metres); and pmax ,
maximum filtration lifetime.
Remark 1 (Team-level H1 needs four centroids). A Vietoris–Rips complex needs at least four vertices to carry a
non-trivial 1-cycle. Three pairwise-connected vertices span a 2-simplex as soon as the last edge enters, so k ≤ 3 cannot
carry a loop. At δ = 23.0 m the 436,648 complete frames split as k ≤ 2 in 93.6%, k = 3 in 6.4%, and k = 4 in the
remaining 141 frames (0.032%). No frame has k > 4. A loop is therefore impossible on all but those 141 frames. On
the 141 frames the computed H1 count is zero, so team-level H1 is absent on the whole sweep. The 1,500-frame sample
contains one of those k = 4 frames, and that frame has no loop either. Team-level loop structure on the typical envelope
would require a different representation (density fields or Delaunay triangulations, for example).


                                                            6

                                                                                    A PREPRINT - D ECEMBER 21, 2026


Table 1: Single-match H1 statistics (primary match, 150 frames). p̄ is the mean of death minus birth over loops, in
metres on the Vietoris–Rips parameter, not a duration in time.

                 Level                  Total            F (%)         L/f         p̄ (m)        pmax (m)
                 Individual (2.75 m)       378     144/150 (96.0%)     2.52    1.931 ± 1.735          12.991
                 Tactical (11.75 m)         25     23/150 (15.3%)      0.17    3.778 ± 2.723          10.771
                 Team (23.0 m)              0        0/150 (0%)        N/A          N/A                 N/A


The two-level H1 pattern extends to all ten matches (1,500 uniformly sampled frames; Table 2). Individual-level
presence is 96.5% ± 1.5% (95% CI 95.6–97.3%), between 94.7% and 98.7% in every match. Tactical presence is
18.8% ± 6.5% (95% CI 15.2–22.7%), ranging from 11.3% to 31.3% across matches. The primary match (15.3%
tactical) sits within one standard deviation of the ten-match mean. The match was chosen for broadcast quality and
event annotation, not for its tactical H1 rate. Conditional mean filtration lifetime on the ten-match sample is 1.886 m at
the individual level and 3.411 m at the tactical level, the same ordering as Table 1.

Table 2: Multi-match H1 statistics (10 matches). Presence = mean ± s.d.   ∑︁ across
                                                                               ∑︁ matches; 95% bootstrap CIs from
1,000 resamples over matches. p̄ is mean filtration lifetime over loops ( p/ H1 ), not the per-frame average that
includes zeros. The s.d. column is the standard deviation of the ten per-match conditional means.

                         Level         Total       Presence (%)       95% CI       p̄ (m)      s.d.
                         Individual    4,039      96.5% ± 1.5%     95.6–97.3%      1.886    0.145
                         Tactical       306       18.8% ± 6.5%     15.2–22.7%      3.411    0.419
                         Team            0         0.0% ± 0.0%         N/A          N/A      N/A

Presence alone cannot separate arrangement from group count, because more centroids close more cycles. The matched
null of Section 2.6 holds k fixed and draws points uniformly inside the observed convex hull (hull vertices are not kept),
so only the arrangement is randomised. Against that null, tactical presence is 18.8% compared with 9.1%, an excess of
+9.7 percentage points (Table 3). Table 4 shows where the excess arises. No loops appear in the 40.6% of frames with
four or fewer tactical groups. Presence then rises from 9.3% at k = 5 to 67.0% at k = 8 and stays above the null at
every such k. At the individual level the null rate is already 91.4%, since about twenty centroids in a bounded region
almost always close a cycle, so the observed excess is modest (+5.1 percentage points).

Table 3: H1 presence against a group-count- and hull-matched null (10 matches, 1,500 frames, 200 null replicates per
frame). Excess is in percentage points, with 95% bootstrap CIs over matches.

                              Level          Observed      Null      Excess      95% CI
                              Individual         96.5%     91.4%     +5.1       [+3.9, +6.1]
                              Tactical           18.8%     9.1%      +9.7      [+7.3, +12.2]


3.3   Closed cycle structures

All 403 primary-match H1 bars have a simple-cycle representative from the reduction in Section 2.5. The cycle is
present at birth by construction: its longest edge is the birth value. The cycles have four to thirteen vertices, and 352 of
the 403 have four, five, or six. Figure 3 shows sample frame 95 at both levels. The left column is the vertex set after
clustering. The right column is the representative of largest p on that set. At δ = 2.75 m the cycle has eight vertices,
seven of them singleton clusters and one a pair, and the edges run from 6.9 to 15.6 m (p = 6.540 m). At δ = 11.75 m
the cycle has six groups, one a 14-player single-linkage cluster, and the edges run from 14.6 to 22.1 m (p = 9.942 m).
The two cycles are not the same bar: they use different vertices and are born at 15.6 m and 22.1 m. Figure 4 shows
those bars on the persistence diagram, together with every finite H1 bar on the primary match. The bars of largest p in
Table 1 are not used for the figure: the individual-level bar of largest p (frame 141) is a near-collinear sliver.

3.4   Sensitivity analysis

Detection is not confined to the adopted cutoff. Tactical H1 counts fall monotonically as the cutoff widens. On the
primary match’s 150 frames, sweeping δ ∈ [6, 16] m gives 275 loops (87.3% of frames) at δ = 6 m and none at


                                                             7

                                                                                   A PREPRINT - D ECEMBER 21, 2026


Table 4: Tactical-level H1 presence by group count k, against the matched null of Table 3 (10 matches, 1,500 frames).

                                       k    Frames      Observed     Null     Excess
                                     ≤4       609         0.0%       0.4%     −0.4
                                      5       344         9.3%       4.1%     +5.2
                                      6       252        26.6%      12.0%     +14.5
                                      7       149        51.0%      21.7%     +29.3
                                      8        94        67.0%      33.4%     +33.6
                                     ≥9        52        84.6%      49.0%     +35.6


δ = 16 m. The operative range is [6, 14] m (Table 5). The adopted cutoff δ = 11.75 m lies at the conservative end of
that range (15.3% frame presence).

                        Table 5: Tactical-level cutoff sensitivity (150 frames, primary match).

                                    δ (m)    Total H1      Frame presence    Mean k
                                    6           275              87.3%         13.4
                                    8           162              68.0%          9.8
                                    10           78              42.7%          7.0
                                    11.75        25              15.3%          5.0
                                    12           21              12.7%          4.8
                                    14            5               3.3%          3.5
                                    16            0               0.0%          2.8


3.5   Complementarity of the two H1 levels

Addressing question 3, the two H1 levels carry distinct rather than redundant information. Over 1,500 uniformly
sampled frames, total individual and tactical H1 persistence correlate weakly (Spearman ρ = 0.234, p < 0.001; 95%
bootstrap CI [0.181, 0.276]). The same holds for loop counts (ρ = 0.205, p < 0.001). The finding does not depend on
whether the comparison uses total persistence or loop counts.
Co-occurrence exceeds chance (Fisher odds ratio 6.12, p = 0.002; bootstrap CI [2.32, 16.33]), but the association is
one-sided (Table 6). In 1,167 frames an individual loop appears without a tactical partner. In only two frames does the
reverse occur. Because individual loops are present in almost every frame, joint presence is expected once a tactical
loop forms, and it does not imply that the two levels record the same structure. The weak rank correlation therefore
remains the main evidence for complementarity.

                        Table 6: Frame counts of H1 presence at the two levels (1,500 frames).

                                                      Tactical H1 present   Tactical H1 absent
                          Individual H1 present              280                   1,167
                          Individual H1 absent                2                      51

Bottleneck distance between the two levels’ diagrams has median 1.456 m and 95th percentile 3.556 m. The 95th
percentile is close to the ten-match tactical mean bar length, 3.411 m (Table 2). Landscape L2 distance has median
5.477. The levels differ by roughly as much as their features are large, not by a small perturbation of one shared pattern.

3.6   Event correlation

Addressing question 4, total persistence moves with on-ball events. The comparison is a construct-validity check against
measurement noise. It uses 103,856 SkillCorner event–topology pairs from the ten matches.
For each event, ∆ is the change in mean total persistence from the five 1 Hz frames before the event to the five after it
(Section 2.6). At the individual level, an on-ball engagement is followed by a drop. The mean change is ∆ = −0.253 m
(n = 8,927, Wilcoxon signed-rank p < 10−13 ). Build-up is followed by a rise. The mean change is ∆ = +0.700 m
(n = 618, Wilcoxon signed-rank p < 10−7 ). At the tactical level the mean changes are ∆ = −0.056 m for engagement


                                                             8

                                                                                  A PREPRINT - D ECEMBER 21, 2026


(n = 8,927, of which 3,738 are exact zeros; Wilcoxon signed-rank p = 0.013 on the remainder) and ∆ = +0.339 m
for build-up (n = 618, of which 153 are exact zeros; p < 10−5 ).
The event classes were specified in advance, and the p-values are nominal. Multiple-testing control and a football
reading of these shifts belong to a companion manuscript.

4     Discussion
4.1   Recovered organisational levels

The three H0 regimes (individual, tactical, and team) are the named group-count targets of Section 2.3, read from the
pooled group-count curve on every complete frame of the ten matches (Figure 2). Those regimes remain over a range of
δ rather than appearing only at the adopted cutoffs. The metre values are specific to this corpus. Another domain still
requires the interaction lengths to be re-derived.
The tactical distance is the point on that curve where the mean group count lies nearest five, and where frames with at
least four groups are still common (Figure 2c). On the 1 Hz diagnostic subset, the silhouette score has one interior local
maximum, at 7.0 m. That distance is a small-group alternative. Once frames that have collapsed to a single group are
omitted, the score rises again through the two-envelope regime (Supplementary Figure S2). We record that curve and
keep the group-count cutoff.

4.2   Two H1 regimes

Scale-attributable homology detects loops at two of the three recovered levels. Individual-level loops are frequent, and
tactical-level loops are rarer, with longer filtration lifetime (Tables 1–2; Figure 4). The 150-frame subsample does not
resolve formation or dispersion of loops between samples (Section 2.1).
On the primary match, every finite H1 bar has a simple-cycle representative, present at birth by construction (Figure 3).
Detection is not confined to the adopted cutoff (Section 3.4). Tactical H1 is detected on the band [6, 14] m, not only at
an isolated optimum.
The pipeline therefore reports three H0 regimes and two H1 regimes. A team-level loop needs four centroids. Four
centroids occur in 141 of 436,648 frames, and none of those frames has a loop (Remark 1). Recovering team-level loop
structure on the typical envelope would require a different representation, such as spatial density fields or Delaunay
triangulations. Linkage choice changes tactical H1 counts by nearly an order of magnitude; that caveat is taken up in
Section 4.5.

4.3   Distinct structure at two levels

The two H1 levels carry distinct rather than redundant information (Section 3.5): Spearman ρ = 0.234 on total
persistence, one-sided co-occurrence (Table 6), and bottleneck distance on the order of the tactical mean bar. These
statistics do not test whether the tactical diagram is a coarsening of the individual diagram.

4.4   Construct validity

Total persistence moves with on-ball events (Section 3.6). At the individual level, an engagement is followed by a mean
drop of 0.253 m, and build-up by a mean rise of 0.700 m. At the tactical level, both classes move in the same directions
as at the individual level. This is a construct-validity check against measurement noise. Multiple-testing control and a
football reading of the shifts belong to a companion manuscript.

4.5   Limitations

Linkage selection is a substantive methodological choice for the composed map (cluster at δ, then Vietoris–Rips on
centroids). Across a 600-frame, four-match comparison sample, single linkage detects 106 tactical-level H1 loops.
Complete linkage detects 802. Ward’s method detects 822. The difference is almost an order of magnitude. Point-cloud
stability theorems do not bound this map when single-linkage merges jump; characterising diagram stability under
clustering is an open problem we defer to follow-on work. The gap is large enough to change which scientific picture
the data support, not merely the precision of one estimate. We retain single linkage because its definition is the most
direct reading of spatial proximity. Its tendency to chain is a likely source of the gap with complete linkage and Ward’s
method; resolving that gap is left open.


                                                            9

                                                                                  A PREPRINT - D ECEMBER 21, 2026


A more principled selection criterion would come from the dynamical system itself, rather than from clustering-quality
metrics alone. One candidate is the linkage under which a governing equation for a persistence functional admits
the sparsest representation, in the sense of sparse identification of nonlinear dynamics. The functional would be
the landscape L2 norm or the tactical H1 total-persistence sequence. Operationalising this would require a choice
of dynamical state, a defence of the recovered library against the Akaike information criterion (AIC), the Bayesian
information criterion (BIC), or cross-validation, and a check that the persistence sequence is lower-dimensional under
the selected linkage. We defer this to the forthcoming full-season work. A population-sized sample of match sequences
is what makes the sparsity comparison meaningful.
A landscape-path stability criterion (minimise variation of the persistence landscape under small perturbations of δ)
remains a future estimator of the tactical cutoff. It is computable with the landscape infrastructure of Section 3.5. We
defer it to the persistence-landscape companion work. Section 3.4 reports the [6, 14] m tactical H1 band as an empirical
property around the adopted 11.75 m.
All data analysed here are broadcast-derived tracking at 10 Hz. Broadcast tracking typically offers lower spatial
precision than higher-frequency optical systems. That may affect the magnitude of filtration lifetimes reported. The
structural findings (the three H0 regimes, the H1 presence rates, and the sensitivity profiles) depend on relative rather
than absolute spatial precision. We expect, but have not tested, that they are robust across tracking technologies. A
direct comparison of filtration lifetimes against optical tracking data remains for future work.

4.6   Outlook

Two extensions are in progress. The ten-match evidence base is being scaled to a full season of Championship matches.
The season will characterise population-level distributions of H0 and H1 counts, filtration lifetimes, and landscape
norms, and will test whether matches carry a stable tactical signature at population scale. It is also the sample on which
the linkage criterion above can be evaluated, because a sparse governing equation for a persistence functional needs a
population of match sequences. Separately, persistence landscape dynamics are being developed so that each match is a
path through landscape space. That representation is the setting in which the landscape-stability cutoff can be evaluated,
with the match-level landscape, not the per-frame summary, as the resampling unit.

5     Conclusion
By construction, each diagram is computed on the centroids of one organisational level. On this corpus the named
group-count targets are met at 2.75 m, 11.75 m, and 23.0 m, and all ten match means lie in the acceptance bands. On
the primary match, every finite H1 bar has a simple-cycle representative, present at birth by construction. Tactical loops
exceed the group-count-matched null of Section 2.6 by 9.7 percentage points (Section 3.2). The two loop-bearing levels
are associated at Spearman ρ = 0.234, co-occur one-sidedly, and have bottleneck distance on the order of the tactical
mean bar (Section 3.5). Football was the measurement setting. Applying the pipeline to another bounded competitive
system requires re-deriving the interaction lengths, which is not tested here.

Declarations
Competing Interests

The authors have no competing interests to declare.

Acknowledgements

The authors thank SkillCorner for use of the open broadcast tracking dataset.

Funding

This research received no specific grant from any funding agency in the public, commercial, or not-for-profit sectors; it
was conceived and conducted independently by the authors.

Data Availability Statement

Positional tracking data were provided by SkillCorner under an open-data licence (https://github.com/SkillCo
rner/opendata). Analysis code, pipeline configuration, pinned requirements.txt, and the result files used for the


                                                           10

                                                                                    A PREPRINT - D ECEMBER 21, 2026


figures and tables in this paper are included with the manuscript materials and will be released in a dedicated public
repository at arXiv posting, deposited in the Swansea University Zenodo community.

Supplementary note: temporal autocorrelation
Headline H0 and H1 tables use the uniform 150-frame rule of Section 2.1. Supplementary Figure S1 is a diagnostic on
the primary match at 1 Hz; it does not choose the stride. Generate with pipeline/steps/09_acf_supplement.py.

Supplementary note: clustering-quality diagnostics
The cutoffs in Figure 2 are read from the group-count curve, not from a clustering-quality score. For completeness we
record three standard diagnostics on a deterministic 1 Hz subset (every 10th complete frame): the Calinski–Harabasz
index, the mean silhouette score, and the Shannon entropy of cluster sizes (information-content). Silhouette is undefined
when a frame collapses to a single cluster (k = 1); those frames are omitted rather than coded as 0. None of these
curves selects the adopted cutoffs.
The silhouette rises again beyond the tactical level. This is an artefact of the shrinking k ≥ 2 subsample: as δ grows,
only frames that still hold two or more widely separated envelopes contribute, and such configurations are trivially well
separated. The only interior silhouette local maximum is at 7.0 m, a small-group alternative that we report but do not
adopt.

Supplementary note: SkillCorner match identifiers
Ten A-League matches from the SkillCorner open repository. Home and away names are those recorded in the tracking
files. The primary match is used for single-match H1 tables, cycle geometry, and Figure S1.

                                         Table S1: SkillCorner match identifiers.
                        SkillCorner ID     Home                 Away                 Role
                        1886347            Auckland FC          Newcastle            multi-match
                        1899585            Auckland FC          Wellington P FC      multi-match
                        1925299            Brisbane FC          Perth Glory          multi-match
                        1953632            CC Mariners          Melbourne City       multi-match
                        1996435            Sydney FC            Adelaide United      primary
                        2006229            Melbourne City       Macarthur FC         multi-match
                        2011166            Wellington P FC      Melbourne V FC       multi-match
                        2013725            Western United       Sydney FC            multi-match
                        2015213            Western United       Auckland FC          multi-match
                        2017461            Melbourne V FC       Auckland FC          multi-match




                                                           11

                                                                                                                     A PREPRINT - D ECEMBER 21, 2026




                          2.75 11.75        23

                                                                                                                           1.0
                     20         H0 = 19              (a)                       20                       (b)                                             (c)
Mean group count k




                                                                                                                                             feasible
                                                                                                                                             δ ≤ 13.5 m
                                     22                                                                                    0.8




                                                                H0 per frame
                     15              20                                        15




                                                                                                                P(k ≥ 4)
                                                                                                                           0.6
                                     18
                     10                   0.0     2.5     5.0                  10
                                                                                                                           0.4
                              H0 = 5




                                                                                                                                        11.75 m
                     5                                                         5                                           0.2
                                                 H0 = 2

                                                                                                                           0.0
                     0                                                         0
                          0    10      20         30      40                        0   10        20   30   40                   0   10           20   30     40
                                                                                        Cutoff δ (m)



                                                 H0 = 20                                               H0 = 7                                          H0 = 2




                              10 m                   (d)                                10 m            (e)                          10 m                   (f)




   Figure 2: Cutoff selection from the group-count curve. Sweep on all complete frames of the ten SkillCorner matches
   (436,648 frames); not the 150-frame sample T̃ of Section 2.1. Grid δ ∈ [0.25, 40.0] m at 0.25 m. (a) Pooled mean
   group-count curve k(δ) (black) with the ten per-match curves (grey). Targets are group counts: k = n − 3 = 19 (most
   agents resolved), k = 5 (a few coordinating groups; a loop needs four vertices), and k = 2 (two spatial envelopes;
   team labels withheld, agreement with sides not tested). Circles mark the inversion at 2.75, 11.75, and 23.0 m (top
   axis); the inset zooms the individual rule. (b) Per-frame group-count k distribution (median, interquartile band, and
   5th–95th centile band). Vertical brackets are the acceptance intervals [15, 22], [4, 10], and [1, 2.5]; orange dots are the
   ten per-match means, all inside. Frame-to-frame variance is why the acceptance intervals, not a single per-frame count,
   define the test. (c) Feasibility of the tactical rule. k is the number of groups in a frame and P (k ≥ 4) the fraction of
   frames with at least four; the adopted 11.75 m sits at P = 0.80, inside the feasible region (δ ≤ 13.5 m). (d–f) The
   same cutoffs on primary-match sample frame 95 (k = 20, 7, 2; one frame, near the pooled targets 19, 5, 2). Coloured
   hulls are multi-player clusters, grey are singletons; colours distinguish separate topological components in this frame,
   not player teams. Each pitch carries a 10 m scale bar. Clustering-quality diagnostics are in Supplementary Figure S2
   and are not the selector.




                                                                                             12

                                                                                           A PREPRINT - D ECEMBER 21, 2026




                                                                                    13.1 m 10.1 m
                                                                           10.9 m                 9.5 m

                                                                           8.0 m
                                                                                               15.6 m
                                                                             6.9 m
                                                                                  14.2 m




           10 m                                      (a)                     10 m                                  (b)




                                                                           21.5 m
                                                                 21.9 m



                                                                                       22.1 m


                                                                  21.1 m


                                                                                      21.2 m
                                                                           14.6 m



           10 m                                      (c)                     10 m                                  (d)


Figure 3: Cutoff versus filtration on one sample frame of SkillCorner match 1996435 (sample frame 95). Left: vertex
set after clustering at δ. Gold markers belong to this row’s cycle clusters; the hull in (c) is the 14-player single-linkage
cluster; dashed circles have radius δ on the cycle vertices only. Right: H1 representative of largest p on those vertices
(p = 6.540 m and p = 9.942 m). Cycle edges are filtration distances (6.9–15.6 m in (b); 14.6–22.1 m in (d)). The
longest edge is the birth value. Panel (d) draws centroids, not the absorbed players. These are the longest bars on
frame 95, not the longest on the match; the cycles have eight vertices in (b) and six in (d). A 10 m scale bar is shown on
each panel. Uniform sample, n = 150 frames, every 290th complete frame (the same rule as the ten-match analysis).




                                                            13

                                                                                                               A PREPRINT - D ECEMBER 21, 2026




                                                       p = 6.540 m
                                    22                                                                    32
                                           (a)                                                                      p = 9.942 m
                                                                                                                                             (b)
                                    20                                                                    30
                        Death (m)




                                                                                              Death (m)
                                    18                                                                    28


                                    16                                                                    26


                                    14                                                                    24


                                    12                                                                    22

                                          12     14   16   18     20   22                                      22     24    26    28    30    32
                                                      Birth (m)                                                             Birth (m)




                                         (c)



                                                                                                                            individual p̄ = 1.931 m
                                                                                                                            tactical p̄ = 3.778 m

 Individual (n = 378)




    Tactical (n = 25)

                        0                         2               4               6                       8                10            12
                                                                            Filtration lifetime p (m)


Figure 4: Finite H1 bars at two organisational levels on the primary match (uniform 150-frame sample). (a) Individual
and (b) tactical persistence diagrams for sample frame 95, the same frame as Figure 3. The marked pair is the bar of
largest p on that frame (p = 6.540 m and p = 9.942 m), whose geometric representative appears in Figure 3. (c) Every
finite bar on the primary match, one track per organisational level (378 individual, 25 tactical). The dashed ticks are
Table 1’s p̄: the mean of these bar lengths. The two levels are not superimposed: that would recreate the mixing of
Section 1.2. The individual-level bar of largest p in Table 1 (frame 141) is a near-collinear sliver and is not the cycle
shown in Figure 3.




                                                                             14

                                                                                                            A PREPRINT - D ECEMBER 21, 2026




                                                               Topological summaries, Sydney FC vs Adelaide United (1 Hz)
                           1.0                                                                              H0 tactical
                                                                                                            total H1 persistence, individual
                                                                                                            total H1 persistence, tactical
                           0.8                                                                              uniform\_150 stride (29 s)


                           0.6
         autocorrelation




                           0.4

                           0.2

                           0.0

                                 0                                   10       20           30          40               50                     60
                                                                                         lag (s)
Figure S1: Autocorrelation of frame-level topological summaries on SkillCorner match 1996435 at 1 Hz. Series:
tactical H0 , and total H1 persistence at the individual and tactical levels. The dashed red line is the uniform-150 stride.
                                     Metric (min-max scaled)




                                                               1.0          7m      Calinski-Harabasz
                                                                                    Silhouette
                                                               0.8                  Information-content

                                                               0.6

                                                               0.4

                                                               0.2

                                                               0.0
                                                                     0        10             20        30                40
                                                                                    Cutoff δ (m)
Figure S2: Clustering-quality diagnostics on the 1 Hz subset, each min-max scaled to [0, 1] for display: the Calinski–
Harabasz index, the mean silhouette score, and information-content. Solid vertical lines mark the adopted cutoffs (2.75,
11.75, 23.0 m); the dotted line marks the interior silhouette local maximum (7.0 m). The silhouette rise at large δ
reflects the shrinking k ≥ 2 subsample, not a better partition. These quality metrics are diagnostics, not the selector.




                                                                                        15

                                                                                 A PREPRINT - D ECEMBER 21, 2026


References
 [1] David J. T. Sumpter. The principles of collective animal behaviour. Philosophical Transactions of the Royal
     Society B, 361(1465):5–22, 2006. doi: 10.1098/rstb.2005.1733.
 [2] James E. Herbert-Read, Andrea Perna, Richard P. Mann, Timothy M. Schaerf, David J. T. Sumpter, and Ashley
     J. W. Ward. Inferring the rules of interaction of shoaling fish. Proceedings of the National Academy of Sciences,
     108(46):18726–18731, 2011. doi: 10.1073/pnas.1109355108.
 [3] Herbert Edelsbrunner, David Letscher, and Afra Zomorodian. Topological persistence and simplification. Discrete
     & Computational Geometry, 28(4):511–533, 2002. doi: 10.1007/s00454-002-2885-2.
 [4] Herbert Edelsbrunner and John Harer. Computational Topology: An Introduction. American Mathematical Society,
     Providence, RI, 2010.
 [5] Gunnar Carlsson. Topology and data. Bulletin of the American Mathematical Society, 46(2):255–308, 2009. doi:
     10.1090/S0273-0979-09-01249-X.
 [6] Elizabeth Munch. A user’s guide to topological data analysis. Journal of Learning Analytics, 4(2):47–61, 2017.
     doi: 10.18608/jla.2017.42.6.
 [7] Frédéric Chazal and Bertrand Michel. An introduction to topological data analysis: fundamental and practical
     aspects for data scientists. Frontiers in Artificial Intelligence, 4:667963, 2021. doi: 10.3389/frai.2021.667963.
 [8] Robert Ghrist. Barcodes: the persistent topology of data. Bulletin of the American Mathematical Society, 45(1):
     61–75, 2008. doi: 10.1090/S0273-0979-07-01191-3.
 [9] David Cohen-Steiner, Herbert Edelsbrunner, and John Harer. Stability of persistence diagrams. Discrete &
     Computational Geometry, 37(1):103–120, 2007. doi: 10.1007/s00454-006-1276-5.
[10] Ulrich Bauer. Ripser: efficient computation of Vietoris–Rips persistence barcodes. Journal of Applied and
     Computational Topology, 5(3):391–423, 2021. doi: 10.1007/s41468-021-00071-5.
[11] Peter Bubenik. Statistical topological data analysis using persistence landscapes. Journal of Machine Learning
     Research, 16(1):77–102, 2015.
[12] Kelin Xia and Guo-Wei Wei. Persistent homology analysis of protein structure, flexibility and folding. International
     Journal for Numerical Methods in Biomedical Engineering, 30(8):814–844, 2014. doi: 10.1002/cnm.2655.
[13] Yasuaki Hiraoka, Takenobu Nakamura, Akio Hirata, Emerson G. Escolar, Kaname Matsue, and Yasumasa Nishiura.
     Hierarchical structures of amorphous solids characterized by persistent homology. Proceedings of the National
     Academy of Sciences, 113(26):7035–7040, 2016. doi: 10.1073/pnas.1520877113.
[14] Chad M. Topaz, Lori Ziegelmeier, and Tom Halverson. Topological data analysis of biological aggregation models.
     PLoS ONE, 10(5):e0126383, 2015. doi: 10.1371/journal.pone.0126383.
[15] Kedi Gu, Liang Yan, Xiang Li, Xiaojun Duan, and Jiye Liang. Change point detection in multi-agent systems
     based on higher-order features. Chaos, 32(11):113117, 2022. doi: 10.1063/5.0100230.
[16] Magnus Bakke Botnan and Michael Lesnick. An introduction to multiparameter persistence. In Representations
     of Algebras and Related Structures, pages 77–150. EMS Press, Berlin, 2023. arXiv:2203.14289.
[17] Juni Schindler and Mauricio Barahona. Analysing multiscale clusterings with persistent homology, 2023.
[18] Gunnar Carlsson and Facundo Mémoli. Characterization, stability and convergence of hierarchical clustering
     methods. Journal of Machine Learning Research, 11:1425–1470, 2010.
[19] Joachim Gudmundsson and Michael Horton. Spatio-temporal analysis of team sports. ACM Computing Surveys,
     50(2):22:1–22:34, 2017. doi: 10.1145/3054132.
[20] Thomas U. Grund. Network structure and team performance: The case of English Premier League soccer teams.
     Social Networks, 34(4):682–690, 2012. doi: 10.1016/j.socnet.2012.08.004.
[21] Javier M. Buldú, Javier Busquets, Ignacio Echegoyen, and Franc Seirulò. Defining a historic football team: using
     network science to analyse Guardiola’s FC Barcelona. Scientific Reports, 9:13602, 2019. doi: 10.1038/s41598-0
     19-49969-2.
[22] SkillCorner. SkillCorner open broadcast tracking data. https://github.com/SkillCorner/opendata, 2024.
     Accessed August 2026.
[23] The GUDHI Project. GUDHI user and reference manual. https://gudhi.inria.fr/, 2024. Version 3.11.0.
[24] Guillaume Tauzin, Umberto Lupo, Lewis Tunstall, Julian Burella Pérez, Matteo Caorsi, Anibal M. Medina-
     Mardones, Alberto Dassatti, and Kathryn Hess. giotto-tda: A topological data analysis toolkit for machine learning
     and data exploration. Journal of Machine Learning Research, 22(39):1–6, 2021.


                                                          16

                                                                             A PREPRINT - D ECEMBER 21, 2026


[25] Christopher Tralie, Nathaniel Saul, and Rann Bar-On. Ripser.py: A lean persistent homology library for Python.
     Journal of Open Source Software, 3(29):925, 2018. doi: 10.21105/joss.00925.




                                                       17

