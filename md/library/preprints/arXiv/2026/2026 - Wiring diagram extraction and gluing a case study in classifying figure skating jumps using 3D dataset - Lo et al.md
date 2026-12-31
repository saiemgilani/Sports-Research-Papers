<!-- source: library/preprints/arXiv/2026/2026 - Wiring diagram extraction and gluing a case study in classifying figure skating jumps using 3D dataset - Lo et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.27598 -->
<!-- authors: Jason Lo; Mohammadnima Jafari -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-31; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Wiring diagram extraction and gluing: a case study in classifying figure skating jumps using 3D dataset

                                             WIRING DIAGRAM EXTRACTION AND GLUING: A CASE STUDY IN CLASSIFYING FIGURE SKATING
                                                                        JUMPS USING 3D DATASET


                                                                                        JASON LO AND MOHAMMADNIMA JAFARI


                                                 A BSTRACT. Hasse clustering is an algorithm developed in [8] that extracts common patterns in sequential data and rep-
                                                 resents them in graphical forms. As the number of expected clusters grows, however, the algorithm can become infeasible
                                                 to run due to combinatorial complexity. In this article, we describe a theory of gluing wiring diagrams, allowing iterative
                                                 applications of Hasse clustering to achieve the same result as a single application. We test our theory in the context of
                                                 classifying videos of figure skating jumps.




                                                                                                       C ONTENTS
                                           1. Introduction                                                                                                                      1
                                           2. Wiring diagrams                                                                                                                   2
                                           3. Hasse clustering: updated algorithm                                                                                               4
arXiv:2607.27598v1 [cs.AI] 30 Jul 2026




                                           4. A case study: jumps in figure skating                                                                                             5
                                           5. Extracting sequences from figure skating videos                                                                                   6
                                           6. A theory of gluing wiring diagrams                                                                                                8
                                           7. Example: gluing wiring diagrams from figure skating data                                                                         11
                                           8. Concluding remarks                                                                                                               13
                                           References                                                                                                                          13



                                                                1. I NTRODUCTION                                 clustering grows combinatorially, making it unfeasible to
                                                                                                                 run when hardware is limited to a personal computer.
                                         1.1. The problem. Hasse clustering is an algorithm                          In this paper, we give two strategies for mitigating
                                         that extracts common patterns from sequences and rep-                   the limitations imposed by this combinatorial complex-
                                         resents the patterns as graphs called wiring diagrams [8,               ity. First, we develop a theory of ‘gluing’ wiring dia-
                                         Algorithm 6.7]. A wiring diagram can be thought of as a                 grams that result from multiple iterations of Hasse clus-
                                         directed graph where each vertex is labeled with an ab-                 tering. Second, we give an updated version of [8, Al-
                                         stract concept, and the arrows in the graph indicate the                gorithm 6.7] that generates fewer Hasse diagrams along
                                         order relations among the concepts [7]. For example,                    the way, thereby reducing the amount of RAM needed to
                                         the following wiring diagram, where the vertex labels                   run Hasse clustering.
                                         are movement characteristics shown by a figure skater,
                                         can act as a representation of the axel jump:                           1.2. Testing our theory. To test our theory of gluing
                                                                                                                 wiring diagrams, we consider the problem of classify-
                                                                                                                 ing jumps in figure skating. In figure skating, there are
                                                      skating                  takeoff without
                                                     forward                      toe assist
                                                                                                                 6 types of jumps: toe loop, flip, lutz, salchow, loop, and
                                                                                                                 axel. These jumps are distinguished by four pairs of tech-
                                                                                                                 nical features [14, 4]:
                                                  leaning on the              landing on a foot                       (i) Forward/backward direction: During the ap-
                                                  “outside” edge            different from takeoff                        proach to the jump, is the skater facing forward
                                                                                                                          or backward relative to the direction of travel?
                                                 F IGURE 1. Defining features of an axel                             (ii) Inside/outside edge: During the approach to the
                                                 jump.                                                                    jump, is the skater leaning on the “inside” or
                                                                                                                          the “outside” edge of the blade that is in contact
                                         When the number r of distinct patterns within the data                           with the ice?
                                         is large, or when the number of possible terms that ap-                    (iii) Toe/edge jump: Does the skater use the “free
                                         pear in the sequences is large, the complexity of Hasse                          leg” to tap the ice on their toes to assist with
                                           Date: July 31, 2026.
                                                                                                             1

2


         takeoff? A jump is called a toe jump if such a       cycles in a graph that forms the backbone of the clus-
         move - called a ‘toe pick’- occurs, and an edge      tering process. In Section 4, we explain in detail how
         jump otherwise.                                      different jumps in figure skating can be represented as
    (iv) Same/different landing foot: Does the skater         wiring diagrams.
         land on a foot that is the same, or different,          In Section 5, we describe the process of applying it-
         from the foot that was last in contact with the      erative Hasse clustering to the FS-Jump3D dataset and
         ice before takeoff?                                  state the results. In Section 6, we give the theoreti-
                                                              cal foundation for gluing wiring diagrams from iterative
An ideal jump involves the occurrence of one feature          Hasse clustering. Theorem 6.6 is our main mathemati-
from each of the four pairs above, arranged in a certain      cal result - it says that under the right conditions, gluing
configuration. For example, Figure 1 shows the configu-       together wiring diagrams from iterations of Hasse clus-
ration for an axel.                                           tering produces the same result as applying Hasse clus-
    In principle, if an autonomous system can recognize       tering just once (if allowed by hardware).
the aforementioned technical features of a jump from             In Section 7, we give an extended example that ex-
videos of skaters, it can translate each video into a se-     plains how the theory in Section 6 can be implemented
quence of features, and then Hasse clustering would be        in practice, and explain the outcome when the theory is
able to sort a collection of videos into clusters according   applied to the results from our experiment in Section 5.
to the detected configurations of the features. In other      We end the article with Section 8, where we give a quick
words, if an autonomous system already has the ability        summary of this article followed by remarks on further
to detect lower-level concepts such as individual techni-     applications of our framework of wiring diagrams.
cal features of a jump, it would be able to identify and
learn higher-level concepts (jumps) through Hasse clus-
                                                                                2. W IRING DIAGRAMS
tering.
    In testing our theory of gluing wiring diagrams,          2.1. Graph theory - notation and terminology. In this
we used the FS-Jump3D dataset accompanying [11].              article, we will think of a directed graph G as a quadru-
This dataset contains 240 videos and corresponding 3D         ple (V, A, s, t) where V is the set of vertices, A is the set
motion-capture data of 4 athletes performing all 6 types      of arrows, and s, t : A → V are the source and target
of jumps. Running Hasse clustering on all 240 videos          functions, respectively, such that an arrow a ∈ A points
with r = 6 (since we expect 6 clusters, one for each          from s(a) to t(a).
jump), however, is unfeasible. As a result, we first ap-
plied Hasse clustering to the 240 videos using only three     2.2. Category theory. A category in mathematics is a
of the four pairs of technical features, leaving out the      collection of objects and morphisms that satisfies a list
inside/outside edge pair; this allowed us to run Hasse        of axioms. The reader may refer to references such as
clustering with r = 5, with the downside being flip and       [2, 10, 9] for an introduction to category theory. For
lutz jumps were indistinguishable and formed a single         this article, the reader may simply think of the objects
cluster. In the second iteration of Hasse clustering, we      of a category O as the elements of a set, and a mor-
again used three pairs of technical features, but this time   phism in O as an arrow that points from one object to
including the inside/outside edge pair; this allowed us to    another. We will abuse notation and write O to denote
separate the flip-lutz combined cluster into two separate     the set of objects in O. (We will always assume O is a
clusters that correspond to flip and lutz, respectively.      ‘small’ category.) There are rules governing morphisms
    We then glued the wiring diagrams from the two it-        in a category, including:
erations of Hasse clustering to recover the full wiring-          (1) Whenever there is a morphism f from object x
diagram representations of flip and lutz jumps. Over-                 to object y, and a morphism g from object y to
all, we produced 6 clusters from the 240 videos - with                object z, we can compose these morphisms and
one cluster corresponding to each type of jump - and ob-              obtain a morphism gf from x to z.
tained the full wiring diagrams for flip and lutz. (We            (2) For every object x in O, there is an identity mor-
could have applied more iterations of Hasse clustering                phism 1x from x to itself. The identity mor-
to recover the full wiring diagrams of toe loop, salchow,             phisms satisfy the following property: for ev-
loop, and axel as well, but it was not necessary since our            ery morphism f in O, say from x to y, we have
primary goal was to sort the videos into 6 clusters and               f 1x = f = 1y f .
to demonstrate the process of gluing.)                           The category of sets, denoted set, is a category in
1.3. Outline of this article. In Section 2, we recall         which objects are sets and morphisms are functions. The
some basic definitions and results surrounding wiring di-     identity morphism 1S for a set S is simply the identity
agrams from [7, 8]. In Section 3, we give the pseudo-         function from S to itself. Using category theory gives
code for an updated version of Hasse clustering (Algo-        us a formal language for comparing directed graphs and
rithm 1), and prove a result on the absence of certain        the concepts they represent.

                                                                                                                           3


2.3. Wiring diagram graphs. A wiring diagram, as de-             Then we define R(J) to be the category where the ob-
fined in [8, Definition 2.1], is a directed graph where          jects are the quasi-skeleton WD graphs whose set of ver-
each vertex is labeled with a sensor reading. By en-             tices is J, and where there is a morphism G1 → G2
coding simpler concepts and the relations among them,            whenever R(G2 ) ⊆ R(G1 ).
wiring diagrams provide a framework for representing                Intuitively, there is a morphism G1 → G2 in the cate-
complex concepts [7]. In this article, we adopt the fol-         gory R(J) whenever the WD graph G1 “generalizes” to
lowing definition of a wiring diagram, which is slightly         G2 , in the sense that G2 contains less information than
more general than [8, Definition 2.1]. Note that this            G1 , but all the information in G2 is consistent with that
definition uses the observation [8, Remark 2.3] that the         within G1 .
underlying graph of a wiring diagram is precisely a di-
                                                                 2.6. Operations on sequences and graphs. We recall
rected acyclic graph (DAG).
                                                                 some more terminology and constructions in [8] that
Definition 2.4. (Wiring diagram) Given a category O,             will be used in the rest of this article.
a wiring diagram (WD) over O is a quintuple W =                     Let X be a finite set. If s is a sequence in which all
(V, A, s, t, L) where (V, A, s, t) is a directed graph, called   the terms are elements of X, then we say s is a sequence
the underlying graph of W , and L is a function from V           in X. We say s is a simple sequence if all the terms
to the set of objects in O. That is, a wiring diagram W is       in the sequence are distinct. We also say a wiring dia-
a directed graph in which every vertex v is labeled with         gram W = (V, A, s, t, L) over O is simple if the function
an object L(v) in O. A directed graph is called a wiring         L : V → O is injective, i.e. all the vertex labels in W are
diagram graph if it is the underlying graph of a wiring          distinct.
diagram.                                                            Given a finite set X, a sequence s in X and a subset
2.4.1. How to read a wiring diagram. Given a wiring              J of X, we write mJ (s) to denote the sequence obtained
diagram W as above, the label L(v) at a vertex v should          from s by omitting all the terms that are not in J.
be thought of as an event. Given an arrow a from vertex             Given a set V and a subset S ⊆ V × V , we can as-
x to vertex y in W , we should think of the event L(x)           sociate to S a directed graph G with set of vertices V
as having to occur before the event L(y). For example,           and where there is an arrow x → y in G if and only if
the wiring diagram in Figure 1 says that before taking           (x, y) ∈ S. Also, we say a subset P ⊆ V × V is a poset if
off without a toe assist, the skater should be skating on        the relation ⪯ on V defined by
a forward outside edge; then, the skater should land on
                                                                              x ⪯ y if and only if (x, y) ∈ P
the opposite foot from takeoff. Altogether, these events
with the described order make up the concept of an axel      gives a partial order on V . Note that whenever P ⊆
jump.                                                        V × V is a poset, the graph associated to it is a DAG pro-
    Following [8, Definition 2.4], we say a WD graph G       vided we ignore all the loops that arise from reflexivity
is quasi-skeleton if it satisfies two conditions:            of the partial order.
                                                                In Definition 2.7 below, by the ‘transitive reduction of
    (a) For any two distinct vertices v, v ′ in G, there is
                                                             a poset’,  we mean the transitive reduction (in the sense
         at most one arrow from v to v ′ .
                                                             of  [1, Section  1]; see also [8, Definition 3.3]) of the
    (b) For any two distinct vertices v, v ′ in G, if there
                                                             graph   associated  to the poset.
         is a path of length at least 2 from v to v ′ , then
         there is no arrow from v to v ′ .                   Definition 2.7. (restriction of a graph) [8, Definition
                                                             5.13] Suppose G is a quasi-skeleton WD graph with set
The authors proved in [8, Theorem 3.7] that a graph is a
                                                             of vertices V . For any subset U ⊆ V , we define the graph
quasi-skeleton WD graph if and only if it is the transitive
                                                             GU to be the transitive reduction of the poset
reduction of a poset (i.e. a Hasse diagram).
                                                                                    R(G) ∩ (U × U )
2.5. The      category      of    quasi-skeleton         WD
graphs. Quasi-skeleton WD graphs with the same set and refer to it as the restriction of G with respect to U .
of vertices form a category [8, Definition 4.2], con-           As a special case of [8, Definition 5.9], given a simple
structed as follows: Suppose J is a finite set. For any sequence
quasi-skeleton WD graph G whose set of vertices is J,                               s : s1 , s2 , · · · , sn
we define the set                                            in a finite set X, we write stg(s) to denote the path graph
R′ (G) := {(x, y) ∈ J×J : there is an arrow x → y in G}.                            s1 → s2 → · · · → sn
We then define R(G) to be the set obtained by forcing    The following is a slight modification of [8, Definition
transitivity and reflexivity on R′ (G). Equivalently, 5.6]:

  R(G) = {(x, y) ∈ J × J : there is a path x → y in G}           Definition 2.8. (consistent wiring diagram) Let s be a
                                                                 simple sequence in a finite set X, and G a quasi-skeleton
                                       ∪ {(x, x) : x ∈ J}.       WD graph where all the vertices lie in X. We say s is

4


consistent with G, or that G is consistent with s if, for any      (iii) There is a morphism P → G in the category
vertices x, y in G such that there is a path from x to y in              R(V ).
G, both x and y appear in s and x appears earlier than y        The intuition is that every morphism from a path quasi-
in s.                                                           skeleton WD graph G′ to a quasi-skeleton WD graph G
   The notion of a flattening will be useful when we            must factor through a flattening of G (see [8, Proposi-
compare path WD graphs (e.g. stg(−) of simple se-               tion 5.16, Theorem 5.23]).
quences) to non-path WD graphs:
Definition 2.9. [8, Definition 5.18] Suppose G is a             3. H ASSE CLUSTERING : UPDATED ALGORITHM
quasi-skeleton WD graph with set of vertices V . We say       In [8, Algorithm 6.7], the authors introduced an al-
a graph P is a flattening of G if the following conditions gorithm referred to as Hasse clustering that extracts pat-
are satisfied:                                             terns from data. The input of the algorithm includes se-
                                                           quences, while the output consists of wiring diagrams
                                                           that represent common themes within the data. We
     (i) P is a path graph.                                present here Algorithm 1, an updated and more stream-
    (ii) The set of vertices of P is also V .              lined version of Hasse clustering.


Algorithm 1 An updated version of Hasse clustering [8, Algorithm 6.7]
Input: a finite set X, a collection of simple sequences s(1) , ..., s(p) in X, a subset J = {e1 , · · · , em } of X, a real
number t ∈ [0, 100], and a positive integer r.
Output: a finite set C = {C1 , · · · , Cl } such that: (i) each Ci is a nonempty set of size at most r; (ii) each element
of each Ci is a quasi-skeleton WD graph with vertex set J.
Notation: Below, we will write R(J) to denote the set of objects in that category.

    1: For each 1 ≤ i ≤ p, let Si be the set of all quasi-skeleton WD graphs G with vertex set J satisfying: if there is a
       path from ea to eb in G (where a ̸= b), then ea , eb must both appear in the sequence s(i) and ea must appear
       before eb . (In other words, s(i) is consistent with G.)
                  p
    2: Set S = ∪i=1 Si .
    3: Find all nonempty subsets C of S such that: (i) |C| ≤ r; (ii) given any two distinct elements G1 , G2 ∈ C, there
       are no morphisms between G1 and G2 in R(J); (iii) the proportion of indices i such that Si contains at least
       one element of C is at least t%, i.e.
                                           {i ∈ Z : 1 ≤ i ≤ p, Si ∩ C ̸= ∅}
                                                                            ≥ t%.
                                                           p

    4: Let G be a directed graph where the vertices are the subsets C identified in line 3. Given two distinct vertices
        ′   ′′                               ′     ′′                    ′                             ′′
       C , C in G, declare an arrow from C to C if, for every G′ ∈ C , there exists some G′′ ∈ C such that there is
       a morphism from G′ to G′′ in the category R(J).
    5: The output C will be the set of all vertices C in G such that there are no arrows going into C in G.


3.1. There are three main differences between this ver-                quasi-skeleton WD graphs that are generaliza-
sion of Hasse clustering (Algorithm 1) and its predeces-               tions of the stg(s(i) ), thus reducing demand on
sor [8, Algorithm 6.7]:                                                memory.
                                                                   (3) In this version, we require condition (ii) in line
       (1) In the previous version, each element of the                3 of the algorithm, whereas this condition is ab-
           output set C is a collection of path matrices of            sent in the previous version. Informally, con-
           DAGs. In the current version, each element of               dition (ii) demands that we exclude any set C
           the output C is a collection of DAGs.                       that contains redundant information: if G1 , G2
       (2) In the previous version, the algorithm would                are two objects in R(J) with a morphism be-
           generate all the quasi-skeleton WD graphs with              tween them, say α : G1 → G2 and G1 , G2 both
           vertex set J and then, for each such graph                  lie in C, then R(G2 ) is a subset of R(G1 ) and
           G, identify the set of all sequences s(i) such              C would not appear as a vertex in the graph G
           that G ∈ Si . This approach leads to memory                 constructed in line 4.
           demand that grows exponentially as the size
           of J increases (e.g. see the table in [8, Sec-     A priori, we do not know if the directed graph G
           tion 6.8]); the current approach considers only constructed in Algorithm 1 is acyclic. Nonetheless, we

                                                                                                                         5


can show that any directed cycle that exists must not go       4.1.       Since forward/backward direction and in-
through vertices C with cardinality r as a set.                side/outside edge occur before a toe pick (if there is one)
Lemma 3.2. In the graph G from line 4 of Algorithm 1, a        in an “ideal” jump, the configuration of features for each
directed cycle cannot contain any vertex C with |C| = r.       of the six jumps can be represented as a wiring diagram.
                                                               Using the notation in Table 2, the WD graph for each of
Proof. Suppose G contains a cycle that passes through          the six jumps is listed in (4.1.1) below.
some C 0 with |C 0 | = r. Since arrows in G are defined                   Feature                        Symbol
only between distinct vertices, there must be a sequence                  forward direction              e1
of vertices in G                                                          backward direction             e2
                     C 0, C 1, · · · , C m                                outside edge                   e3
with m ≥ 2, C 0 ̸= C 1 and C 0 = C m , such that for every                inside edge                    e4
0 ≤ i ≤ m − 1 and every G ∈ C i , there exists G′ ∈ C i+1                 toe pick (toe jump)            e5
such that there is a morphism G → G′ in R(J).                             no toe pick (edge jump)        e6
                                                                          same landing foot              e7
   As a result, for every G ∈ C 0 there is a sequence of
                                                                          different landing foot         e8
morphisms in R(J)
(3.2.1)             G = G0 → G1 → · · · → Gm                           TABLE 2. Symbols for features in a fig-
                                                                       ure skating jump.
where Gi ∈ C i for all 0 ≤ i ≤ m. In particular, there
is a morphism from G to Gm in R(J) while they both
are elements of C 0 = C m . By condition (ii) in line 3 of                                              / e5   / e7
                                                           (4.1.1)             toe loop       e2         :
Algorithm 1, Gm must be equal to G, giving us                                                        uuu
(3.2.2)                                                                                            uu
                                                                                              e3
  R(G) = R(Gm ) ⊆ R(Gm−1 ) ⊆ · · · ⊆ R(G0 ) = R(G);
                                                                                  flip        e2        /e     / e8
since R(G) is a finite set, equality must hold through-
                                                                                                      uu: 5
                                                                                                     u
out. Since a poset has a unique transitive reduction, it                                           uu
follows that all the Gi are equal and all the morphisms                                       e4
in (3.2.1) are identity morphisms. Since this holds for
                                                                                 lutz         e2        / e5   / e8
                                                                                                         :
every G ∈ C 0 , it follows that C 0 is a subset of C 1 and
                                                                                                     ttt
so r = |C 0 | ≤ |C 1 |. Since C 1 is a vertex in G, however,                                       tt
                                                                                              e3
we have |C 1 | ≤ r which forces |C 1 | = r and in turn
C 0 = C 1 , which is a contradiction.                    ■                     salchow        e2         /e    / e8
                                                                                                      tt: 6
                                                                                                     t
                                                                                                   tt
       4. A CASE STUDY: JUMPS IN FIGURE SKATING                                               e4
   In figure skating, there are six types of jumps: axel,                        loop         e2        / e6   / e7
                                                                                                         :
toe loop, loop, salchow, flip, and lutz. Different jumps                                             uuu
are distinguished by four pairs of technical features that                                         uu
                                                                                              e3
were mentioned in Section 1.2:
                                                                                 axel         e1        /e     / e8
     (i) forward/backward direction;
                                                                                                      tt: 6
                                                                                                     t
    (ii) inside/outside edge;                                                                      tt
   (iii) toe/edge jumps;                                                                      e3
   (iv) same/different landing foot.
                                                                   In general, wiring diagrams can be used to detect the
   We summarize the presence or absence of these fea-          potential presence of a concept within data, or to clas-
tures in each jump in Table 1.                                 sify the different concepts within data via Hasse cluster-
jump        forward/    inside/      toe/        landing       ing. Below, we describe what detection and classification
            backward     outside      edge          foot       mean in the context of figure skating data.
toe loop     backward    outside       toe          same
flip         backward     inside       toe        different    4.2. Detection. Armed with the wiring diagram for
lutz         backward    outside       toe        different    each jump as in (4.1.1), one can take any video contain-
salchow      backward     inside      edge        different    ing a figure skating jump, extract a sequence of features,
loop         backward    outside      edge          same       and compare the sequence with the wiring diagrams in
axel          forward    outside      edge        different    (4.1.1) to detect the type of jump in the video. This gives
                                                               an example of using wiring diagrams to detect behaviors.
           TABLE 1. Features of the six jumps in               In the language of [8], the jump in a video can be iden-
           figure skating.                                     tified by checking which wiring diagram in (4.1.1) has

6


the extracted sequence of events as a ‘flattening’ [8, Def-       In this work, we use the FS-Jump3D dataset created
inition 5.19].                                                 in [11]. This dataset contains videos and corresponding
4.3. Classification. In theory, given a collection of          3D motion-capture data (in JSON format) from 12 view-
videos of figure skaters performing jumps of all six           points, for four skaters performing axel, flip, loop, lutz,
types, if specialist algorithms are available to determine     salchow, and toe loop jumps, with ten videos for each
whether each feature in Table 1 occurs, then one can           skater and each jump. In total, there are 240 videos.
produce a temporal sequence of such features from each         These videos can be converted to sequences in the finite
video and feed all these sequences into Algorithm 1. The       set X = {e1 , · · · , e8 } via a process outlined below.
algorithm is then expected to sort the sequences into          5.1. Low-level cue extractors. For each of the four
six clusters, each corresponding to a wiring diagram in        features associated to each jump (features (i) through
(4.1.1). We test this idea in the next section.                (iv) in Section 1.2), we wrote a low-level script to ex-
                                                               tract a broad set of numerical cues from the 3D motion-
    5. E XTRACTING SEQUENCES FROM FIGURE SKATING               capture data. For each jump feature, the name of the
                           VIDEOS                              corresponding script and examples of cues considered
   In order to use wiring diagrams for either classify-        are listed in Table 3. These low-level scripts do not con-
ing (sorting into clusters) or detecting jumps in figure       sider how these cues might be correlated - they only aim
skating videos, we first need to convert these videos into     to extract a broad set of parameters for later processing.
sequences of features.


               Jump feature            Script name                      Examples of 3D motion cues computed in
                                                                        script
        forward/backward direction     detect_forward_backwar           Direction of the takeoff skate relative to
                                       d_from_c3d.py                    travel; whether the heel or ankle leads;
                                                                        torso and shoulder orientation relative to
                                                                        the skater’s travel direction.
            inside/outside edge        detect_edge_type_from_           Foot, ankle, knee, and hip geometry near
                                       c3d.py                           takeoff; the curvature, lean, and lateral po-
                                                                        sition of the skater’s approach path, normal-
                                                                        ized for body and limb scale.
              toe/edge jump            detect_toe_pick_from_c           Whether a toe contacts the ice before take-
                                       3d.py                            off; toe/heel motion and release timing.
        same/different landing foot    detect_same_foot_from_           Which skate carries weight just before take-
                                       c3d.py                           off and which skate first becomes the
                                                                        weight-bearing skate after landing.

                          TABLE 3. Jump features and their corresponding low-level scripts.


                Feature               Model                           Profile                   20% Test      LOSO
          Forward/backward            Logistic regression             takeoff_core                97.92%      99.58%
            Inside/outside            L1 logistic regression          normalized_full            100.00%     100.00%
               Toe/edge               Histogram gradient boosting     full                        95.83%      89.17%
       Same/different landing foot    Histogram gradient boosting     aux_fused                   91.67%      81.25%

                           TABLE 4. Model accuracies for 80/20 train-test split and LOSO.


5.2. Classifiers. For each of the four jump features, we           The profile for a classifier might involve cues from a
then trained a classifier that detects that feature from       low-level script for a different jump feature. For exam-
a jump video and its 3D motion-capture data. For ex-           ple, the profile for inside/outside edge consists of the
ample, the toe/edge classifier determines whether a toe        full sets of cues from its corresponding low-level script,
pick occurs (as in a toe jump) or does not occur (as in an     whereas the profile for same/different landing foot con-
edge jump) during the jump. Different sets of cues from        sists of cues from its corresponding low-level script as
the low-level scripts in 5.1 were tested during training,      well as that for toe/edge.
to see which sets perform better in transfer across differ-
ent skaters. We refer to these sets of cues as profiles.

                                                                                                                                   7


    In training the classifiers for forward/backward di-                  inside/outside edge classifier to sort the mem-
rection, toe/edge, and same/different landing foot, only                  bers into clusters which we expected to corre-
80% of the 240 videos were used; the other 20% were                       spond to flip and lutz jumps.
reserved for testing. Once the optimal profiles for these
three jump features were selected in building the classi-       This process of ‘iterative clustering’ motivated by the
fiers, the classifiers were also retrained using video data     combinatorial complexity of Algorithm 1 led to the ques-
from only three of the skaters; the classifiers were then       tion of how wiring diagrams produced in different stages
tested on the videos of the fourth skater - we call this the    can be pieced together to form a more comprehensive
leave-one-skater-out (LOSO) scheme. The LOSO scheme             picture. We develop a theory in Section 6 to give an
aims to show how robust our models are in transfer              answer to this question.
across different skaters. For inside/outside edge, the
same training schemes were run, but using only flip and         5.4. Constructing sequences of events. Once the four
lutz videos - the reasons are explained below. Results          classifiers were trained, they were applied to each of
from accuracy tests for these classifiers are recorded in       the 240 videos. (The inside/outside edge classifier only
Table 4. Figure 3 shows the confusion matrices for these        has a 67.5% accuracy when tested on all 240 videos,
classifiers.                                                    but this is not surprising since it was trained using only
                                                                videos for flip and lutz jumps.) Each video thus pro-
    A reason for using only flip and lutz videos for train-
                                                                duced a collection of four events ei , one from each of the
ing the inside/outside edge classifier was that this jump
                                                                pairs {e1 , e2 }, {e3 , e4 }, {e5 , e6 }, {e7 , e8 }. The four events
feature is needed only when one tries to distinguish
                                                                were then ordered using staged ordering, whereby the
between flip and lutz jumps. If we merge flip and
                                                                order of e1 , e2 , e3 , e4 (forward/backward direction and
lutz jumps into a single family, then all five jumps
                                                                inside/outside edge) is determined by the natural order
(toe loop, flip/lutz, salchow, loop, axel) can be distin-
                                                                in which they occur in the particular video, followed by
guished from one another using just three features: for-
                                                                e5 or e6 (toe/edge), and then e7 or e8 (same/different
ward/backward, toe/edge, and same/different landing
                                                                landing foot). This choice of ordering is informed by
foot.
                                                                our theory in 4.1. The natural order among e1 , e2 , e3 , e4
5.3. Motivation for iterative Hasse clustering. The             was determined using the video frames containing nu-
two main reasons for restricting the training data for the      merical cues feeding into the low-level scripts in Section
inside/outside edge classifier, however, are the follow-        5.1. Overall, we obtained 240 sequences s(i) (where
ing: (1) If we run all four classifiers on all 240 videos, we   1 ≤ i ≤ 240) in the set X = {e1 , · · · , e8 }.
would obtain 240 sequences in the set X = {e1 , · · · , e8 }.
                                                                5.5. Results from iterative Hasse clustering. We ran
Since we expect these 240 sequences to be sorted into
                                                                Algorithm 1 (Hasse clustering) in two iterations as out-
6 clusters under Algorithm 1 according to the 6 jump
                                                                lined in 5.3. The results are described below.
types, we would choose r = 6 and J = X = {e1 , · · · , e8 }
as input for Algorithm 1. The complexity of this algo-          5.5.1. The first iteration. In the first run of Algorithm
rithm, however, scales combinatorially as r increases,          1, we used the following input parameters: X and s(i)
making r = 6 unfeasible to run on a personal computer.          for 1 ≤ i ≤ 240 as in 5.4, J = {e1 , e2 , e5 , e6 , e7 , e8 }, r =
(2) Distinguishing between inside and outside edge can          5, and t = 95. Note that this omits the use of the in-
be tricky, and this is a known difficulty in figure skating     side/outside edge classifier.
[13]. We tried training the inside/outside edge classi-            Algorithm 1 returned an output C with only one el-
fier using 80% of the videos for all six types of jumps,        ement C, which in turn has five elements. These five
but the accuracy was only 75% in the 80/20 split test           elements (which are quasi-skeleton WDs) are listed in
and 71.25% for LOSO. As a result, we could not reliably         Table 5 along with:
use the inside/outside edge classifier on all 240 videos
in sorting them into clusters.                                         • size: the number of sequences s(i) that were
    In order to keep r ≤ 5 for the algorithm to run on our               sorted into that cluster, i.e. the number of in-
hardware, we ran clustering using Algorithm 1 in two                     dices i such that Si contains that particular
iterations:                                                              graph;
      • In the first iteration, we used only the for-                  • % total: ‘size’ divided by 240, the total number
        ward/backward, toe/edge, and same/different                      of sequences, as a percentage;
        landing foot classifiers, for which we expect                  • jump: the jump whose ‘ideal’ wiring diagram in
        five clusters based on the ideal WD graphs in                    (4.1.1) restricts to this particular quasi-skeleton
        (4.1.1). Flip and lutz jumps were expected to                    WD graph with respect to the subset J (see Def-
        form one cluster since they are indistinguishable                inition 2.7 for the restriction of a graph);
        using only the three classifiers above.                        • purity: the percentage of sequences in this clus-
      • In the second iteration, we focused on the clus-                 ter for which the jump type is correctly identi-
        ter containing flip and lutz jumps, then used the                fied.

8


                                      graph                size    % total       jump          purity
                             e1        / e6       / e8      40     16.7%          axel     40/40 = 100%
                             e2         / e5      / e7      41     17.2%       toe loop    39/41 = 95.1%
                             e2          / e5     / e8      76     31.7%       flip/lutz    (see Table 6)
                             e2           / e6    / e7      40     16.7%          loop     39/40 = 97.5%
                             e2            / e6   / e8      42     17.5%       salchow     40/42 = 95.2%

         TABLE 5. WD graphs produced by Hasse clustering using jump features other than inside/outside
         edge.
                                        graph            size   % total   jump          purity
                                              /
                                     e2     mm6 e5        38    50.0%      lutz     38/38 = 100%
                                        mmmm
                                     e3
                                                /
                                     e2
                                         mmmmm6 e5       38       50.0%      flip   38/38 = 100%
                                        m
                                     e4

         TABLE 6. WD graphs produced by Hasse clustering using jump features other than same/different
         landing foot.

   The cluster sizes in Table 5 sum to fewer than 240                 respectively. Indeed, the graphs in Table 6 are the re-
because we chose a value of t strictly less than 100. This            strictions of the ‘ideal’ versions in 4.1.1 with respect to
choice allowed for errors in the classifiers (which did               the subset {e1 , e2 , e3 , e4 , e5 , e6 }.
not achieve perfect accuracy in the tests reported in Ta-                 Figure 2 summarizes the pipeline and results of our
ble 4) and irregularities in the input data for Algorithm             method in the case of figure skating data.
1 (e.g., if a skater performed a jump in an “atypical”                    In Section 6, we outline a theory of how WD graphs
fashion). Consequently, sequences that were inconsis-                 from multiple iterations of Hasse clustering can be com-
tent with the common themes of the majority could re-                 bined to give larger graphs that represent the subclus-
main unassigned to clusters. Using t = 100 would have                 ters. We also give a theoretical example in Example 7.1
required all 240 sequences to belong to a cluster, po-                that illustrates the theory for data under “perfect condi-
tentially causing the resulting wiring diagrams to be too             tions”, and compare it with results from our experiment
general to convey useful information.                                 in this section.
5.5.2. The second iteration. In the second run of Algo-
rithm 1, we used the same X as in the first run, but with
J = {e1 , e2 , e3 , e4 , e5 , e6 }, r = 2, and t = 100. The algo-              6. A THEORY OF GLUING WIRING DIAGRAMS
rithm returned an output C with one element C, which                      In this paper, we analyzed data from figure skating
in turn has two elements. The analogue of Table 5 for                 by performing two iterations of Hasse clustering. In the
these two clusters is shown in Table 6. In this iteration,            first round, we refrained from using the inside/outside
we chose t = 100 because our inside/outside edge clas-                edge classifier; in the second round, we applied the
sifier had a 100% accuracy on flip and lutz jumps (see                inside/outside edge classifier to data on which it was
Table 4).                                                             specifically trained and for which it achieved an accuracy
5.5.3. Discussion of results. In the first iteration of               rate of 100% (see Table 4). This motivates the following
Hasse clustering, 239 of the 240 videos in the FS-                    theoretical question:
Jump3D dataset were sorted into 5 clusters. (One of
                                                                          If we perform Hasse clustering multiple times using
the 240 videos was not assigned to any cluster.) We ex-
                                                                            different subsets of events, how can we relate the
pected four of these clusters to correspond to axel, toe
                                                                            results to those obtained from performing Hasse
loop, loop, and salchow, with the remaining cluster cor-
                                                                                clustering once using the full set of events?
responding to a mix of flip and lutz jumps. Indeed, our
algorithm returned the correct WD graphs for these clus-                 In the rest of this section, we present some theory
ters: the graphs in Table 5 are exactly the restrictions of           that answers this question in a special case that covers
the respective ‘ideal’ versions in 4.1.1 with respect to the          the figure skating data we studied in Section 5.
subset {e1 , e2 , e5 , e6 , e7 , e8 }.                                   We begin with a lemma that says that when we set
    In the second iteration of Hasse clustering, the                  r = 1 in Algorithm 1 with t = 100, the algorithm returns
flip/lutz cluster from the first iteration was further di-            only one possible graph. Intuitively, this says that if we
vided into two subclusters. The expectation was that                  want to summarize all the sequences in a single graph,
these two subclusters would correspond to flip and lutz,              there is only one way to do so.

                                                                                                    9




F IGURE 2. The complete pipeline of our method in three steps. Part A illustrates the steps that
convert videos to sequences. Part B shows the process of Hasse clustering, while Part C shows the
wiring diagram graphs that result from the two stages of clustering.




                      F IGURE 3. Confusion matrices for the four classifiers.

10


Lemma 6.1. Let X be a finite set, and s(1) , · · · , s(p) sim-     First, we prove the inclusion ⊇ in (6.4.1). Suppose
ple sequences in X, and J a subset of X. Suppose applying (x, y) lies in the right-hand side of (6.4.1) and x ̸= y.
Algorithm 1 with r = 1 and t = 100 to the sequences Then there is a sequence of ordered pairs in X × X
s(1) , · · · , s(p) produces the output C = {{G1 }, · · · , {Gn }}
where each Gi lies in R(J). Then n = 1.                                     (a0 , a1 ), (a1 , a2 ), · · · , (am−1 , am )

                                                                   with m ≥ 1, a0 = x, am = y such that each (ai−1 , ai ) lies
Proof. Let G∗ denote the transitive reduction of the
                                                                   in R(GVi′ ) for some 1 ≤ i′ ≤ n. Since (ai−1 , ai ) lying
graph with vertex set J such that there is a path from
                                                                   in R(GVi′ ) means there is a path pi′ in GVi′ from vertex
vertex a to vertex b in G∗ if and only if, for all i, the
                                                                   ai−1 to vertex ai , the concatenation p1′ . · · · .pm′ gives a
terms a, b both appear in s(i) and a appears before b.
                                                                   path from x to y in the graph G, i.e. (x, y) ∈ R(G).
By construction, {G∗ } must be one of the vertices in the
graph G from line 4 of Algorithm 1.                                    For the converse, suppose (x, y) ∈ R(G). This means
                                                                   there is a path p from x to y in the graph G. Suppose
    Since t = 100, for any 1 ≤ j ≤ n there is a path from
                                                                   p1 , · · · , pk are paths in GV1′ , · · · , GVk′ , respectively, that
vertex x to vertex y in Gj only if the following is true: for
                                                                   satisfy condition (U) for p. That pi is a path in GVi′
all i, both x, y appear in the sequence s(i) and x appears
                                                                   means there is some element (bi−1 , bi ) in R(GVi′ ) such
before y. This means R(Gj ) ⊆ R(G∗ ) for all j, i.e. there
                                                                   that pi has bi−1 , bi as the starting point and end point, re-
is a morphism from G∗ to Gj in the category R(J) for
                                                                   spectively. Since p1 starts at x and pk ends at y, it follows
all j. From line 5 of Algorithm 1, however, there cannot
                                                                   that (x, y) lies in the transitive closure of ∪ki=1 R(GVi′ )
be any arrow pointing to {Gj } in the graph G for any j.
                                                                   which in turn is contained in the transitive closure of
Since {G∗ } is a vertex in G from the previous paragraph,
                                                                   ∪ni=1 R(GVi ). Hence we are done.                                  ■
this means all the Gj must be equal to G∗ , and so n = 1
as claimed.                                                ■
                                                                      The next proposition explains how the common WD
                                                                   graph for a collection of sequences can be glued together
Definition 6.2. (common WD graph) Under the hy-
                                                                   from the common WD graphs of different restrictions of
potheses of Lemma 6.1, Algorithm 1 produces the output
                                                                   those sequences.
C = {{G∗ }}. We will refer to the graph G∗ as the com-
mon wiring diagram graph of the sequences s(1) , · · · , s(p) Proposition 6.5.            Let X be a finite set. Suppose
                                                               (1)            (p)
with respect to J. We take J to be X if J is not specified.   s    , · · · , s    are simple   sequences in X and V1 , · · · , Vn
                                                              are nonempty subsets of X. Let G denote the common WD
6.3. Let G be a quasi-skeleton WD graph with vertex
                                                              graph of the sequences s(1) , · · · , s(p) . For each 1 ≤ i ≤ n,
set X. Suppose V1 , · · · , Vn are subsets of X satisfying
                                                              let Gi denote the common WD graph of the sequences
the gluing condition
                                                              mVi (s(1) ), · · · , mVi (s(p) ). If G and V1 , · · · , Vn satisfy con-
    (U) every path p in G can be written as a concatena- dition (U), then G is the transitive reduction of
         tion                                                                                 n
                                                                                             [
                     p = p1 . · · · .pk                       (6.5.1)                            R(Gi ).
         where each pi is a path in some GVi′ for some                                         i=1

         1 ≤ i′ ≤ n.
                                                                  Proof. By Proposition 6.4, it suffices to show that Gi =
Proposition 6.4. Let G be a quasi-skeleton WD graph GVi for each 1 ≤ i ≤ n. To this end, fix an index i. Since
with vertex set X. If V1 , · · · , Vn are subsets of X satisfying both Gi and GVi are transitive reductions of DAGs with
condition (U), then G is the transitive reduction of              vertex set Vi , it suffices to show that they have the same
                          [n                                      reachability.
                                R(GVi ).                              Suppose there is a path from vertex x to vertex y in
                         i=1                                      G i Then x, y both lie in Vi and, for all 1 ≤ j ≤ p, both
                                                                     .
                                                                  x, y appear in s(j) with x appearing as an earlier term
   Here, by a transitive reduction of a subset of Vi × Vi ,
                                                                  than y. Hence there must be a path from x to y in the
we mean the transitive reduction of the DAG associated
                                                                  graph G, and subsequently there is a path from x to y in
to that subset of Vi × Vi as defined in 2.6.
                                                                  the graph GVi .
Proof. Note that there is a 1-1 correspondence between                Conversely, suppose there is a path from vertex x to
transitively closed DAGs and their transitive reductions vertex y in GVi . This means x, y both lie in Vi and, for all
                                                                                                      (j)
[1, Section 1]. Since G is a quasi-skeleton WD graph, 1 ≤ j ≤ p, both x, y appear in s with x appearing be-
and hence the transitive reduction of a DAG by [8, The- fore y. It follows that for all 1 ≤ j ≤ p, both x, y appear
orem 3.7], it suffices to show                                    in mVi (s(j) ) with x appearing before y, implying there is
                                                  n
                                                                  a path from x to y in Gi , and we are done.               ■
                                                 [
(6.4.1)     R(G) = transitive closure of             R(GVi ).
                                                 i=1                  Theorem 6.6 below answers the following question:

                                                                                                                                        11


    Suppose we run Algorithm 1 on a set of sequences                                           +                         +
                                                                      transitive reduction of G
                                                                                              g
                                                                                               i . Note that R(Gi ) ⊊ R(Gi )
     and obtain an output C = {C1 , · · · , Cl }. Fix any                                  +
                                                                      because (x, y) ∈ R(Gi ) \ R(Gi ).
   1 ≤ i ≤ l. For every G ∈ Ci , how is G related to the                         +
                                                                        Let C denote the set obtained by replacing Gi with
   common WD graph G′ of all the sequences that are
                                                                      G+
                                                                       i in C, i.e.
                    consistent with G?
                                                                                           +
We show that when the elements of Ci satisfy a “non-                                  C = (C \ {Gi }) ∪ {G+          i }.
overlap” condition, the answer is that G and G′ agree.                           +
                                                                 Note that |C | ≤ r since |C| ≤ r. Also, for every s ∈ Qi ,
                                                                           ∗
Theorem 6.6. Let X be a finite set and s , · · · , s sim- since Gi is the common graph of the sequences in Qi
                                                (1)     (p)
                                                                                                                      ∗
ple sequences in X. Fix a positive integer r, and suppose and there is a path from x to y in Gi , x must appear
that, with t = 100 and J = X as the inputs for Algorithm before y in the sequence s; together with the fact that s
1, the output C contains                                         is consistent with Gi (by the definition of Qi ), it follows
                                                                                                       +
                      C = {G1 , · · · , Gm },                    that s is consistent with G         g
                                                                                                       i , and hence consistent with
                                                                   +
                                                                 Gi . Hence
where the Gi are quasi-skeleton WD graphs. Suppose, in                                                     +
addition, that the following condition holds:                          {i ∈ Z : 1 ≤ i ≤ p, Si ∩ C ̸= ∅}
                                                                                                                      ≥ t% = 100%.
     (D) For each 1 ≤ i ≤ p, the sequence s(i) is consistent                                p
          with exactly one of G1 , · · · , Gm .                  That is, conditions (i) and (iii) in line 3 of Algorithm 1
                                                                                          +
For each 1 ≤ i ≤ m, define                                       are satisfied for C . We now show condition (ii) also
                                                                                +
           Qi = {s(j) : s(j) is consistent with Gi }.            holds for C .
                                                                     By the construction of C, if there is a morphism in the
Then Gi coincides with the common WD graph of the se-                                                                       +
                                                                 category R(J) between two elements of C , it must be
quences in Qi .                                                                +
                                                                 between Gi and some Gj where j ̸= i. We divide into
    Note that condition (D) implies that the Qi form a
                                                                 two   cases:
partition of the set {s(i) : 1 ≤ i ≤ p} of all the sequences.
    Conceptually, Theorem 6.6 says the following: when                 (i) There is a morphism Gj → G+                   i : this implies
                                                                                               +
a set of data produces a collection of wiring diagram                       R(G   i ) ⊊  R(G   i   )  ⊆  R(G  j ), contradicting     condi-
graphs G1 , · · · , Gm summarizing the concepts within the                  tion  (ii)  in line    3  of Algorithm     1.
data, if the data points corresponding to distinct Gi form            (ii) There is a morphism G+             i → Gj : this implies
                                                                                               +
clusters (the Qi ) that are disjoint, then each Gi agrees                   R(G   j ) ⊆  R(G   i   ). Note   that   every s ∈ Qi is con-
                                                                                                 ∗
with the common WD graph extracted from its own clus-                       sistent   with    G  i   by  construction      of G∗i , and so
ter.                                                                        every s ∈ Qi is consistent with Gj , contradict-
                                                                            ing assumption (D).
Proof. Fix an index 1 ≤ i ≤ m. Let G∗i denote the com- Therefore, there are no morphisms between any two el-
mon WD graph of the elements of Qi . Our goal is to ements of C + in the category R(J), i.e. C + satisfies con-
show G∗i = Gi . Since Gi , G∗i are both transitive reduc-                                                                      +
tions of DAGs, it suffices to show they have the same dition (ii) in line 3 of Algorithm 1, and so C is one of
reachability.                                                    the vertices in the graph G in line 4 of Algorithm 1.
                                                                                                                                +
    Suppose there is a path from vertex x to vertex y in             Since R(Gi ) ⊊ R(G+        i ), there is an arrow C           → C in
Gi . This means that for all s ∈ Qi , both x, y appear in s      G.  This,   however,     contradicts       the  condition    that  any el-
with x as the earlier term. Hence there must be a path           ement    in  the   output   C   of   Algorithm     1 (in  particular,  the
                    ∗
from x to y in Gi by the definition of Gi .    ∗                 element    C)   has   no  arrows      pointing    to it in G.  Hence   the
    Conversely, suppose there is a path from vertex x to         assumption      that   there   is   no  path  from    x to  y in  G i must
vertex y in G∗i . This means that x appears before y in be false, and we are done.                                                       ■
every sequence s ∈ Qi , and so (x, y) ∈ R(stg(s)) for all
                                                                  7. E XAMPLE : GLUING WIRING DIAGRAMS FROM FIGURE
s ∈ Qi . For the sake of contradiction, suppose there is no
                                                                                                SKATING DATA
                                                +
path from x to y in the graph Gi . Let G      g
                                                i denote the di-
rected graph obtained by adding an arrow from x to y in              In this section, we give an extended example that
the graph Gi . For all s ∈ Qi , by the construction of Qi we showcases how the theory in Section 6 can be imple-
know s is consistent with Gi ; then by [8, Corollary 5.15], mented in practice.
we know there is a morphism stg(s) → Gi in the cate- Example 7.1. Let X = {e1 , · · · , e8 } where the ei are
gory R(J), and so R(Gi ) ⊆ R(stg(s)). Now R(stg(s)) as in Section 4. For this example, let us assume that
is a poset that contains the subset R(Gi ) as well as the we have sequences s(1) , · · · , s(p) for some positive inte-
element (x, y). This means that adding an arrow from ger p, extracted from videos of figure skaters performing
x to y in the graph Gi would not yield a cycle (we are jumps, and that the sequences were extracted using clas-
                            +                       +
assuming x ̸= y), i.e. G g
                            i is a DAG. Let Gi denote the sifiers for the four pairs of features in 1.2, with respect

12


to staged ordering as in 5.4. We also assume the se-        r = 2, and t = 100. The output C contains a set with
quences represent “perfect data” in the sense described     two elements Hf′ , Hlz
                                                                                 ′
                                                                                   that correspond to flip and lutz,
below. Let S = {s(i) : 1 ≤ i ≤ p} denote the set of all the respectively. Since we are assuming S contains perfect
sequences.                                                  data, condition (D) in Theorem 6.6 is again satisfied;
     (1) If a sequence s(i) comes from a video of a writing Qf , Qlz to denote the subsets of Q      ′
                                                                                                         f l consisting
                                                                                                             ′
         skater performing a particular type of jump,       of sequences  that are consistent with H f Hlz , respec-
                                                                                                       ,
                                                                                       ′   ′
         then stg(s ) is a flattening of the WD graph tively, Theorem 6.6 says Hf , Hlz coincide with the com-
                    (i)

         for that jump as in (4.1.1). In particular, s(i) mon WD graphs of sequences in Qf , Qlz , respectively.
         is consistent with the WD graph for that jump.
     (2) Given the ideal WD graph of any jump as in
         (4.1.1), and given any flattening H of that WD
         graph, there is at least one sequence s in S such
         that stg(s) coincides with H. Loosely speaking,
         this means the set S contains all the possible se-
         quences that can occur under staged ordering.
Now run Algorithm 1 on the sequences in S with X as
above and taking J to be
                V1 = {e1 , e2 , e5 , e6 , e7 , e8 },
r = 5, and t = 100. Since we are assuming S consists
of perfect data, the output C contains a set whose el-                  F IGURE 5. WD graphs for flip and lutz
ements are graphs corresponding to toe loop, salchow,                   using events in V2 .
loop, and axel, together with an additional graph Hf l            Finally, note that under staged ordering, every se-
that represents the commonality between flip and lutz         quence s in S has the property that every path in stg(s)
(since the events in V1 are not sufficient to differenti-     is a concatenation of a path in (stg(s))V2 and a path in
ate between flip and lutz, which are distinguished by         (stg(s))V1 . That is, for any s ∈ S, the graph stg(s) and
inside/outside edge at takeoff) - see Figure 4. Note that     V1 , V2 together satisfy condition (U) in 6.3. Therefore,
condition (D) in Theorem 6.6 is satisfied, and so we can      by Proposition 6.5, we can recover the complete WD
partition S into disjoint subsets that correspond to toe      graphs for flip and lutz shown in (4.1.1) using the gluing
loop, loop, salchow, axel, and one subset Qf l that con-      formula (6.5.1):
tains all the sequences that come from either flip or lutz
videos. Theorem 6.6 now says Hf l is precisely the com-             • The WD graph for flip, written in terms of the
mon WD graph of the sequences in Qf l with respect to                 full set of events X, is the transitive reduction
the set V1 .                                                          of R(Hf l ) ∪ R(Hf′ ) which is

                                                              (7.1.1)            e2           / e5   / e8
                                                                                            ||>
                                                                                          ||
                                                                                       |||
                                                                                      |
                                                                                 e4

                                                                    • The WD graph for lutz, written in terms of the
                                                                      full set of events X, is the transitive reduction
                                                                                        ′
                                                                      of R(Hf l ) ∪ R(Hlz ) which is

                                                              (7.1.2)            e2           / e5   / e8
                                                                                             | >
                                                                                          |||
                                                                                        ||
                                                                                      ||
                                                                                 e3

                                                              Note that the WD graphs obtained above via gluing
                                                              agree with the ideal WD graphs for flip and lutz in
         F IGURE 4. WD graphs for jumps using                 (4.1.1).
         events in V1 .
                                                              7.2. Comparison with results in 5.5. The WD graphs
   Next, run Algorithm 1 again, with the same X as be-        that are produced under the first iteration (Figure 4) and
fore but on the sequences in Qf l and with J taken to         the second iteration (Figure 5) coincide with the WD
be                                                            graphs obtained from our actual data in Tables 5 and
               V2 = {e1 , e2 , e3 , e4 , e5 , e6 },           6. Therefore, if we apply the gluing procedure outlined

                                                                                                                                           13


in the last part of Example 7.1 to the actual data in Sec-              other context in which data can be translated to se-
tion 5.5, we would obtain WD graphs (7.1.1) and (7.1.2)                 quences of events. In sports, for example, analyzing se-
which are exactly the ideal graphs for those jumps in                   quences of movements can be useful for training athletes
(4.1.1). This demonstrates that when applied to real                    and developing on-court strategies in basketball [15].
data, the theory for gluing wiring diagrams from itera-                 Depending on whether the events of interest that feed
tive Hasse clustering developed in Section 6 can produce                into Hasse clustering are lower-level body movements
wiring diagrams with greater detail than those produced                 or higher-level plays, our method could potentially be
by a single application.                                                used to classify and detect low-level actions or high-level
                                                                        strategies in a game.
                                                                            More generally, human comprehension and learning
                                                                        rely on action segmentation, which is the fundamental
                  8. C ONCLUDING REMARKS
                                                                        cognitive mechanism of extracting distinct events from a
8.1. Summary. Hasse clustering is an algorithm devel-                   continuous stream of dynamic behavior [3]. Our method
oped in [8] for extracting graphical representations of                 for extracting patterns in sequences for further analy-
concepts - called wiring diagrams - from sequential data.               sis can be layered on top of action segmentation in the
In this article, we considered the problem of applying                  design of reasoning and learning frameworks for au-
Hasse clustering to a dataset iteratively and synthesizing              tonomous systems.
the results. We developed a theory for gluing wiring di-                8.3. Data and code availability. The dataset used in
agrams produced during iterative Hasse clustering, and                  this study, FS-Jump3D, is publicly available from its orig-
demonstrated the implementation of this theory using                    inal repository [12]. The complete implementation of
3D motion-capture data in figure skating. We trained                    our framework is available through two GitHub repos-
specialist algorithms to recognize technical features of                itories. The repository Figure-Skating-Jump-Analysis-
figure skating jumps; these specialist algorithms then al-              Pipeline [5] contains the full pipeline for processing the
lowed us to convert videos of figure skating jumps to se-               FS-Jump3D dataset, extracting the four jump features,
quences of events. Hasse clustering then sorted these se-               training the classifiers, generating symbolic event se-
quences into clusters with high accuracy, and our theory                quences, and reproducing the experiments described in
of gluing allowed us to recover the full wiring diagrams                this paper. The repository Hasse-Clustering [6] contains
of these clusters.                                                      the implementation of the new and legacy Hasse cluster-
8.2. Further applications. Although the primary moti-                   ing algorithm used to generate the wiring diagrams and
vation for iterative Hasse clustering in this article was               clustering results. Together, these repositories provide a
to overcome the combinatorial complexity of our al-                     complete implementation of the methodology presented
gorithm, our method could also be used to synthesize                    in this article and enable researchers to reproduce the
datasets collected and analyzed in separate batches at                  reported experiments and apply the framework to other
different points in time.                                               sequential datasets.
   In addition, despite the focus on figure skating data                8.4. Acknowledgments. This material is based upon
in this article, the framework of analyzing data using                  work supported by the Air Force Office of Scientific Re-
wiring diagrams and Hasse clustering applies to any                     search under award number FA9550-24-1-0268.



                                                               R EFERENCES
 [1] Alfred V. Aho, Michael R Garey, and Jeffrey D. Ullman. The transitive reduction of a directed graph. SIAM Journal on Computing, 1(2):131–
     137, 1972.
 [2] Steve Awodey. Category Theory. Oxford University Press, Inc., USA, 2nd edition, 2010.
 [3] Dare Baldwin, Annika Andersson, Jenny Saffran, and Meredith Meyer. Segmenting dynamic human action via statistical structure. Cogni-
     tion, 106(3):1382–1407, 2008.
 [4] Tracy Grant. Common figure skating jumps explained. Encyclopedia Britannica, 2026. Accessed: July 11, 2026.
 [5] Mohammadnima Jafari. Figure Skating Jump Analysis Pipeline. https://github.com/NimaJafariComp/Figure-Skating-Jum
     p-Analysis-Pipeline, 2026. Accessed: July 29, 2026.
 [6] Mohammadnima Jafari. Hasse Clustering. https://github.com/NimaJafariComp/Hasse_clustering, 2026. Accessed: July 29,
     2026.
 [7] Jason Lo. Quantifying analogy of concepts via ologs and wiring diagrams. Preprint. arXiv:2402.01020 [cs.LO], 2024.
 [8] Jason Lo and Mohammadnima Jafari. From data to concepts via wiring diagrams. arXiv:2511.20138 [cs.AI], 2025.
 [9] Saunders MacLane. Categories for the Working Mathematician. Springer-Verlag, New York, 1971. Graduate Texts in Mathematics, Vol. 5.
[10] David I. Spivak. Category Theory for the Sciences. The MIT Press, 2014.
[11] Ryota Tanaka, Tomohiro Suzuki, and Keisuke Fujii. 3d pose-based temporal action segmentation for figure skating: A fine-grained and
     jump procedure-aware annotation approach. MMSports ’24, page 17–26, New York, NY, USA, 2024. Association for Computing Machinery.
[12] Ryota Tanaka, Tomohiro Suzuki, and Keisuke Fujii. FS-Jump3D Dataset. https://github.com/ryota-skating/FS-Jump3D, 2024.
     Accessed: July 29, 2026.

14


[13] Ryota Tanaka, Tomohiro Suzuki, Kazuya Takeda, and Keisuke Fujii. Automatic edge error judgment in figure skating using 3d pose
     estimation from a monocular camera and imus. In Proceedings of the 6th International Workshop on Multimedia Content Analysis in Sports,
     pages 41–48, 2023.
[14] US Figure Skating. Identifying different jumps: Aspire to jump higher. https://www.bgsu.edu/content/dam/BGSU/ice-arena
     /documents/Identifying-Different-Jumps-Aspire.pdf. Accessed: July 11, 2026.
[15] Jingfei Wang, Liang Zuo, and Carlos Cordente Martínez. Basketball technique action recognition using 3d convolutional neural networks.
     Scientific Reports, 14(1):13156, 2024.

     D EPARTMENT OF M ATHEMATICS , C ALIFORNIA S TATE U NIVERSITY, N ORTHRIDGE , USA
     Email address: jason.lo@csun.edu

     D EPARTMENT OF C OMPUTER S CIENCE , C ALIFORNIA S TATE U NIVERSITY, N ORTHRIDGE , USA
     Email address: mohammadnima.jafari@csun.edu
