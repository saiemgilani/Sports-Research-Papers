<!-- source: library/preprints/arXiv/2026/2026 - Community and hierarchy in directed networks - Jerdee et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.13918 -->
<!-- authors: Maximilian Jerdee; Elizabeth Bruch; M. E. J. Newman -->
<!-- machine conversion from the stored PDF via pdftotext, 2027-01-02; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Community and hierarchy in directed networks

                                                 Community and hierarchy in directed networks
                                                 Maximilian Jerdee1,2 , Elizabeth Bruch1,3,4 , and M. E. J. Newman1,2,4

                                                 This manuscript was compiled on December 10, 2026


                                                 Many networks, such as social networks, ecological and engineered
                                                 networks, and networks of competition in sports, combine a                               Significance
                                                 community structure of tightly knit groups and a hierarchical                            We study community structure and
                                                 structure in which higher-ranked nodes routinely prevail over lower-                     hierarchy in networks, two features
                                                 ranked ones. These two dimensions are often linked, with some                            that are usually studied separately but
                                                 groups systematically outranking others. We introduce a model that                       which can be significantly entwined:
arXiv:2612.13918v1 [physics.soc-ph] 8 Dec 2026




                                                 jointly infers groups, rankings, and the strength of their alignment,                    high-status individuals cluster
                                                 and use it to analyze a variety of networks, revealing a range of                        together in high-status cliques; strong
                                                 behaviors. At one extreme, group and rank are independent and                            sports teams compete in strong
                                                 each group spans the full range of the hierarchy. At the other, group                    leagues. Here we develop a model to
                                                 and rank are perfectly aligned. We quantify a network’s position                         quantify this alignment and use it to
                                                 on this spectrum with an alignment coefficient that measures the                         show that group membership
                                                 fraction of rank variance that lies between groups rather than within                    accounts for more than half of rank
                                                 them. Applying this approach to various empirical networks, we                           variation in networks of sports
                                                 find for example that 67% of the variance in a journal’s prestige                        competition, scientific citations, and
                                                 can be attributed to its subject area, 63% of the variance in a                          school friendships. Whether rank
                                                 football team’s strength can be attributed to the league it plays in,                    differences fall between groups or
                                                 and more than half of the variance in high-school students’ social                       within them is a central question in
                                                 status can be attributed to the friendship groups they belong to.                        theories of inequality and system
                                                 In benchmark tests our model also gives improved performance in                          stability, and our model measures this
                                                 recovering planted groups and in predicting the outcomes of future                       share directly. Exploiting the link
                                                 contests.                                                                                between communities and hierarchy
                                                                                                                                          also sharpens our ability to estimate
                                                                                                                                          both and improves predictions of
                                                 Networks | Community structure | Hierarchy | Bayesian inference
                                                                                                                                          future outcomes.
                                                    Many systems of scientific interest can be usefully represented as networks. In
                                                 this paper we consider large-scale structure in these networks—global patterns
                                                 of organization that reveal themselves when we look at the network as a whole—
                                                 and focus on two types of structure in particular, community and hierarchy.
                                                 Communities are groups of nodes with dense internal connections, such as
                                                 cliques of students in a high school (1). Hierarchies are patterns of superiority
                                                 or dominance, such as the pattern of wins and losses in a sports league (2).
                                                 Each of these settings in fact displays both kinds of structure. High schools are
                                                 cliquish, but they can also be hierarchical: American schools are often depicted
                                                 with cheerleaders or athletic stars at the top of the social ladder and misfits at
                                                 the bottom (3). Similarly, international football has a clear hierarchy of team
                                                 skill and achievement, but it also shows community structure along geographical
                                                 lines since most matches are played between regional opponents (4).
                                                    Well developed statistical tools exist for detecting both community structure
                                                 and hierarchy in networks. Inference methods based on the stochastic block
                                                 model and its variants can identify meaningful groups of nodes in a network,
                                                 the number of such groups, and relationships between them (5–8). Methods
                                                 based on the Bradley–Terry model and related models can infer hierarchy,
                                                 primarily by inspecting the directions of edges, assigning each node a score
                                                 indicating its rank within the hierarchy (9, 10). These methods, however,
                                                 treat community and hierarchy as separate and independent. In this paper
                                                 we consider how they interact. To what extent, for example, do communities           Author affiliations: 1 Santa Fe Institute, 1399 Hyde Park Rd.,
                                                                                                                                      87501, NM, USA; 2 Department of Physics, University of
                                                 consist of nodes with similar rank. That is, how much of the overall variation       Michigan, 48109, Michigan, USA; 3 Department of Sociology,
                                                 in rank lies between communities rather than within them? And how deep is            University of Michigan, 48109, Michigan, USA; 4 Center for
                                                                                                                                      the Study of Complex Systems, University of Michigan, 48109,
                                                 the hierarchy within communities, and how deep is it between them?                   Michigan, USA
                                                    The idea of alignment between communities and hierarchies has been
                                                 discussed in the literature previously and several potential mechanisms have
                                                 been suggested. First, status could shape group membership: through the              2
                                                                                                                                       To whom correspondence should be addressed.          E-mail:
                                                 process known as social closure high-status actors may associate preferentially      mjerdee@santafe.edu



                                                                                                                          1

         Unaligned:                                            Fully aligned:                        Between these two extremes lies a spectrum of possibil-
                                                                                                 ities from parallel to caste-like hierarchies, as illustrated
                                                                                                 in Figure 1. By inferring alignment values from data,
                                      Spectrum                                                   our approach allows us to identify where real networks
 Score




                                                            Score
                                                                                                 reside on this spectrum. As shown in the Results, we
                                                                                                 find evidence of significant group-rank coupling across
                                                                                                 a diverse range of networks, with community structure
                                                                                                 and hierarchy that are neither independent nor perfectly
              Group                                                     Group                    aligned. Looking at international soccer competition, for
Fig. 1. Illustration of the network structures implied by minimum and maximum values
                                                                                                 example, we find communities of teams organized along
of the alignment coefficient. On the left we show the “parallel hierarchy” archetype             regional lines and wide variation in inferred rank both
(α = 0), where all groups span the full range of ranks. On the right, the fully coupled          within and between groups. We find that the communities
“caste-like” archetype (α = 1), where group membership completely determines                     account for approximately 63% of variance in team
rank. Our model reveals where real systems fall along this spectrum, as quantified by
                                                                                                 strength, meaning that group membership communicates
the intraclass correlation coefficient (ICC), the fraction of the variance in rank that is
attributable to group membership.
                                                                                                 substantial information about strength. Moreover, our
                                                                                                 joint model can predict the outcomes of future matches
                                                                                                 with significantly better success than models based on
with one another to form a closed community that excludes                                        hierarchy alone.
people below them (11, 12). Second, group membership                                                 As another example, we apply our method to a network
can confer status: spotted hyenas, for example, form                                             of citations between scientific journals, finding groups of
matrilineal groups in which offspring acquire a dominance                                        journals that divide along roughly disciplinary lines and
rank just below that of their mother (13); adopted                                               wide variation in rank between groups, with theoretical
offspring also acquire a rank similar to the mother                                              disciplines generally ranked higher than applied ones. In
who raised them (14). Third, a common cause could                                                this case about 67% of journal rank is attributable to
produce both effects simultaneously: national soccer                                             group membership. We also study directed networks of
teams play most matches regionally, as we have said,                                             friendship nominations among students in US high schools
but features of nations that affect team strength also vary                                      drawn from the National Longitudinal Study of Adolescent
by region (15), so rank and community membership end                                             to Adult Health (20). We find that, on average, more
up being correlated.                                                                             than half of students’ variation in social status can be
   Methods for jointly estimating network community and                                          accounted for by their group membership, suggesting that
hierarchy have also been proposed previously (16–18), but                                        social standing and group identity are strongly related in
have made the stringent assumption that every member                                             these social systems.
of a community shares the same rank and hence that                                                   In all three systems, group membership accounts for
community and rank are perfectly aligned. In the work                                            roughly half or more of the variation in rank. Treating
presented here we explicitly allow for the possibility that                                      community and hierarchy separately would miss this
they may be less than perfectly aligned, or not aligned                                          important aspect of network organization. Whether rank
at all, and the extent of the alignment is itself a key                                          differences fall between or within groups is also thought
point of interest. We define a model in which network                                            to shape system stability in settings ranging from social
nodes have Bradley-Terry style rank scores but are also                                          inequality to food webs to power grids. We expand on
divided into groups, and the scores are a combination                                            this point in the discussion.
of a portion shared by all group members and portion
that is characteristic of the individual. Nodes in the same                                      Methods
group therefore have a common standing by virtue of
their group membership but also display variation around                                         Consider a network of m directed interactions or edges
the common group center, and the balance between the                                             among n nodes, which we represent by an n × n adjacency
two components measures the extent to which hierarchy                                            matrix A whose entry Aij counts the number of directed
or status can be attributed to individual characteristics                                        edges from node i to node j for i, j = 1 . . . n. Since
versus group membership (19).                                                                    the network is directed, the adjacency matrix A is in
   We quantify this balance with an alignment coeffi-                                            general asymmetric, and it is the violations of symmetry,
cient α that measures the fraction of variance in rank                                           Aij ̸= Aji , that reveal hierarchical structure. Community
accounted for by group identity. (This is equivalent to                                          structure, on the other hand, is encoded in the positions of
the intraclass correlation coefficient used in multilevel                                        the edges, regardless of direction, which can be captured
modeling, but estimated from inferred ranks within                                               by an undirected adjacency matrix Ā whose entries Āij =
inferred groups.) When α = 0, rank does not depend on                                            Aij + Aji count the total number of interactions between i
group membership at all: all groups have the same mean                                           and j in either direction. Our generative model assumes
rank, and rank variation depends solely on the positions                                         that the edge positions represented by Ā depend on the
nodes occupy within their groups. In this case the groups                                        communities while the directions in A depend on the
form parallel, independent hierarchies with no group                                             hierarchy. In this section we first describe the community
ranked higher than any other on average. Conversely,                                             and hierarchy elements of the model separately, then how
when α = 1 all members of a group have the exact same                                            they are coupled together.
rank, and variation in rank is driven entirely by differences
in group averages. This produces a “caste-like” structure                                        Community.  We model edge existence using the stochastic
in which a node’s rank is completely determined by its                                           block model. In this model the n network nodes are
group membership.                                                                                divided into q distinct groups or “blocks,” represented by

                                                                                             2

                                                                                        probability pij that node i wins an interaction with node j
                                                                                        is then assumed to be a function of the difference of
                                    Stochastic Block Model
                                                                                        scores sij = si − sj . Given the scores s and the pattern of
                   Mixing
                  matrix                                                                edges Ā, this gives rise to a likelihood for the directions A
                                                                                                                     ∏︂ (︃Āij )︃ A A
                                                                                                     P (A|Ā, s) =               pijij pjiji .      [3]
                                                                                                                     i<j
                                                                                                                           A ij


                                                                                           In this paper we make the standard assumption that
                 Group
                                                                                        the win probability pij is a logistic function of the score
                                                     Undirected
               membership                                                               difference, as in the widely used Bradley-Terry model (9,
                                                                                        10, 22):
Fig. 2. Stochastic block model of community structure. In the stochastic block
model, nodes are divided into groups—two in this example, indicated by the yellow                                              1              1
circles and blue squares b. The mixing matrix ω specifies the average number of                           pij =                  −s
                                                                                                                                      =               .                    [4]
edges between each pair of nodes based on these groups, in this case 0.20 between                                            1+e   ij   1 + e i −sj )
                                                                                                                                             −(s

nodes of the same group and 0.02 between those of different groups.
                                                                                        This choice has a number of nice properties. If nodes i
                                                                                        and j are equally matched, so that si = sj , then the
an n-vector of integers b where bi = 1 . . . q denotes the                              win probability is exactly a half, as one would expect.
group to which node i belongs. Nodes connect to each                                    If i is much stronger than j, so that si ≫ sj , the win
other according to their group membership, parametrized                                 probability tends to one, and if i is much weaker than j
by a q × q symmetric mixing matrix ω whose entry ωrs                                    the probability tends to zero. And if i is one tier or level
gives the average number of edges between a node in                                     above j, meaning si − sj = 1, then i wins with a fixed
group r and a node in group s for r, s = 1 . . . q. The actual                          probability pij = 1/(1 + e−1 ) ≃ 73%. Score differences
edge counts are independent Poisson random variables                                    can be interpreted as the number of such tiers between
Āij ∼ Poisson(ωbi bj ), giving an overall likelihood for Ā                            nodes, as shown in Fig. 3A, and increasing disparities
of                                                                                      produce more and more predictable wins for the favored
                                                                                        node.
                                      ∏︂ ωbĀiij
                                              bj e
                                                   −ωbi bj
                                                                                           The variation in scores over the entire population tells
                   P (Ā|b, ω) =                             .              [1]         us how many levels there are in all, a measure of the
                                      i<j
                                                Āij !                                  so-called depth of competition (19). We formalize this
                                                                                        concept by introducing
                                                                                                           √ a Gaussian prior on the individual
Figure 2 illustrates the process.                                                       scores of width σ/ 2, so that the prior on the complete
   This describes the model in its forward, or generative,                              vector s is
direction. In our calculations we use it in reverse to                                                           ∏︂ 1         2   2
estimate the communities b given the edge pattern Ā,                                                  P (s|σ) =       √ e−si /σ .               [5]
using Bayesian inference. Assuming that the observed                                                               i
                                                                                                                     σ π
network was generated by the stochastic block model,
we choose standard priors P (b) and P (ω) to represent                                  The difference si − sj between any two individuals is then
our initial assumptions (7, 8) and write the posterior                                  distributed a priori as a Gaussian of width σ, so there
distribution on the parameters as                                                       are σ tiers between the average pair of nodes and we use
                                                                                        this as our measure of the depth of competition. Figure 3B
                P (b, ω|Ā) ∝ P (Ā|b, ω)P (b)P (ω).                        [2]
                                                                                        A                      B                    Gaussian          Bradley-Terry model
We then integrate over the mixing    ∫︁ matrix ω to get
the marginal posterior P (b|Ā) = P (b, ω|Ā) dω. By
                                                                                                                High score




sampling from this posterior using Markov chain Monte
Carlo we can infer the number of groups and the group
members, as well as the uncertainty on those inferences
within the posterior landscape.
   A number of variants of the stochastic block model have
                                                                                        score




been proposed and are in common use, such as degree-
corrected and weighted variants (6, 21), and these can
                                                                                                                                    Individual
                                                                                                                Low score




alternatively be used to define community structure in                                                                                score
our joint model. We describe a number of such variants
in the Supplemental Information, along with details on                                                                                           Undirected       Directed
priors and sampling methods.
                                                                                        Fig. 3. Bradley-Terry model of hierarchy. (A) In the Bradley-Terry model, each node
Hierarchy.Once we have determined the positions of the                                  is assigned a rank score and a score difference of 1 implies that the higher ranked
                                                                                        node wins 73% of the time. Larger score differences produce more decisive results.
edges based on the community structure, the directions                                                                                                                   √
                                                                                        (B) Nodes have scores s drawn from a Gaussian prior distribution of width σ/ 2 so
of the edges are then determined based on the nodes’                                    two nodes typically differ by the depth σ . Given undirected edges Ā, the Bradley-Terry
positions in the hierarchy. The hierarchy is parametrized                               model uses score differences to probabilistically model edge directions A: colored
by an n-vector s of real elements si ∈ (−∞, ∞) that                                     green in this figure when the higher node wins and magenta when the lower node
represent a score or strength for each node i. The                                      does (despite the odds).



                                                                                    3

demonstrates the generative process for the ranking model                                  Gaussian priors
as scores s are first drawn from the Gaussian prior, then
                                                                                                                              n
these scores determine the edge directions.                                                                                  ∏︂   1              2  2

   By fitting the model to data using Markov chain Monte                                              P (s|g, b, σw ) =            √ e−(si −gbi ) /σw .                  [8]
                                                                                                                                σ π
                                                                                                                             i=1 w
Carlo, we can infer the both the scores and the depth for
an observed network, along with their uncertainties. A
                                                                                          We call σw the within-group depth and σb the between-
number of further details of this approach are discussed
                                                                                          group depth as they measure typical differences in these
in the Supplemental Information, including an extension
                                                                                          score components. Figure 4 illustrates an example where
of the model that allows for ties or draws in competition.
                                                                                          differences in group score g systematically raise one group
                                                                                          over another, although there is enough variation within
                                          So far we have
Interaction between community and hierarchy.                                              groups that the groups still overlap.
discussed how a node’s group bi influences which nodes it                                    The decomposition of the scores into a group compo-
interacts with and how its score si informs the directions                                nent and an individual component is reminiscent of a
of those interactions. In this section we introduce a                                     random intercept model, a type of multilevel statistical
joint model that describes the coupling between these                                     model commonly used in the social sciences to capture
two properties.                                                                           group effects, such as the extent to which students’ test
   In the joint model we assume that the strength si of                                   scores depend on which school they attend (23). In our
a node i is composed of two elements, a group score gr                                    case, each node’s score is the sum of a random group
shared with all other nodes in its group r = bi and a                                     effect with variance 12 σb2 and an individual effect with
residual ϵi that reflects the node’s position within that                                 variance 12 σw
                                                                                                       2
                                                                                                         . The total variance is the sum 12 (σb2 + σw
                                                                                                                                                    2
                                                                                                                                                      )
group,                                                                                                √︁
                                                                                                          2    2
                                                                                          and σt = σb + σw measures the overall depth of the
                                                                                          hierarchy.
                                 si = gbi + ϵi .                               [6]           Borrowing an idea from multilevel models, we can also
                                                                                          quantify the fraction of the variance that falls between
In this decomposition, the group scores g represent                                       groups using an intraclass correlation coefficient. We
common rank shared by all individuals in a group, while                                   call this fraction the alignment coefficient, or simply the
the residuals ϵ capture individual variation within groups.                               alignment between groups and scores:
   Just as the prior on the scores, Eq. (5), quantifies
the depth in the Bradley-Terry model, so in the present                                                                             σb2
model each of the two score components has its own prior                                                                 α=       2     2
                                                                                                                                          .                              [9]
                                                                                                                                 σb + σ w
that captures their variation and influence. We assume
the group√scores g to follow a Gaussian distribution of                                   The alignment takes values between zero and one, with
width σb / 2,                                                                             values close to one indicating scores that are determined
                                                                                          almost entirely by group membership and values close to
                                      q                                                   zero indicating that group membership has little effect.
                                     ∏︂   1    2   2
                    P (g|σb ) =           √ e−gr /σb ,                         [7]           Thus the alignment interpolates between the limiting
                                       σ
                                    r=1 b
                                            π
                                                                                          cases depicted in Fig. 1: when α = 0 we have parallel
                                                                                          hierarchies, which corresponds to the treatment of com-
while the residuals
          √         ϵ follow a Gaussian distribution of                                   munity and hierarchy as independent aspects of network
width σw / 2, so that the total scores s have shifted                                     structure, and when α = 1 we have a caste-like structure,

                      Gaussian                           Gaussian                          Stochastic Block Model              Bradley-Terry model
  High score




                                                                        Group 1
  Low score




                         Group                           Individual                       Group 2
                        score                              score

                                                                               Group                                Undirected                         Directed
                                                                            membership

                                      Parameter generation
                                                                                                              Network generation

Fig. 4. Joint model of community and hierarchy. Nodes are assigned to communities—two in this case, denoted by blue and yellow. Vertical position of the nodes in the figure
indicates node score, generated by the two step process where group scores g1 and g2 for the two groups are drawn from a Gaussian distribution of depth σb and then individual
node offsets, drawn from a Gaussian with depth σw , are added to these group scores. In this case g1 < g2 and the blue squares have systematically higher scores than the
yellow circles although not all blue squares rank above all yellow circles. The groups b then determine which edges Ā exist while the scores s determine the directions A.



                                                                                      4

                        Independent                    Coupled                     0.6                            number of groups, and total hierarchical depth, but
              1.00                                                                 0.5                            they vary in two other ways: first by the value of the




                                                                                      NRMI (group recovery)
              0.80                                                                                                alignment, the fraction of the variance that depends on
                                                                                   0.4
(alignment)
                                                                                                                  group membership, and second by the strength of their
              0.60
                                                                                   0.3                            community structure, as quantified by the signal-to-noise
              0.40                                                                                                ratio (SNR) in the network. It is provably impossible to
                                                                                   0.2
              0.20                                                                                                recover groups in pure block model networks when their
              0.00                                                                 0.1                            structural signature is too weak, below the detectability
                                                                                                                  threshold SNR < 1 (25, 26). In Fig. 5, however, we show
                     0.0 0.5 1.0 1.5 2.0 0.0 0.5 1.0 1.5 2.0                       0.0                            that when alignment is high, so that groups and ranks are
                     SNR (group strength) SNR (group strength)                                                    linked, the joint model can use hierarchical information
                                                                                                                  to circumvent this limit and recover the group structure
    Fig. 5. The coupled model recovers groups better than the independent model in
    synthetic tests. The two panels in this figure show the performance of the model with
                                                                                                                  even in cases where it is impossible for the independent
    (right) and without (left) coupling between community and hierarchy, in terms of their                        model to do so. (Further details about the synthetic
    ability to recover planted communities in computer-generated networks. The vertical                           tests are given in the Supplemental Information, where
    dashed line at signal-to-noise ratio (SNR) 1 in each plot indicates the detectability                         we show that the joint model is also better at recovering
    threshold below which no pure community model can recover group structure. When
    group and rank are tightly coupled, the full model can take advantage of the hierarchy
                                                                                                                  the true node hierarchy than the pure hierarchy model.
    and partially recover groups beyond this threshold, as indicated by positive normalized                       We also describe the model’s implementation, as well as
    reduced mutual information (NRMI) (24).                                                                       its extension to multilayer contexts where community and
                                                                                                                  hierarchy are driven by different types of interactions.)
    which is the case studied in previous work that assumed
    group membership entirely determines ranking (16–18).                                                         International football.Turning to real-world networks, for
    By encompassing these limiting cases and the full range of                                                    our first example we study men’s international association
    possibilities in between, our model allows us to estimate                                                     football matches played in the qualifying rounds of the
    where on the spectrum any specific network lies.                                                              2026 FIFA World Cup (27). Our network consists of wins,
                                                                                                                  losses, and draws in 2134 preliminary matches played
                        Collecting the model likelihoods and
    Monte Carlo sampling.
                                                                                                                  between 215 national football teams to decide if and how
    priors, we now obtain a joint posterior distribution over                                                     they will compete in the main events of the World Cup.
    groups b, scores s and g, and the depth parameters σb                                                         When applied to this network, our model sorts the teams
    and σw :                                                                                                      into 12 communities, which are organized along geographic
                                                                                                                  lines as shown in Fig. 6. Simultaneously, it finds a steep
    P (b, s, g, σw , σb |A)                                                         [10]                          hierarchy of team strength, with a total depth of σt ≃ 4.33
                                                                                                                  skill tiers. We find an alignment coefficient of α = 0.63,
              ∝ P (A|Ā, s)P (s|g, b, σw )P (g|σb )P (σw )P (σb )P (b|Ā).                                        meaning that 63% of the variance in rank is explained
    We then integrate over the group scores g to get the                                                          by group membership. In our Bayesian analysis, the
    marginal posterior P (b, s, σw , σb |A) and use this posterior                                                90% credible posterior interval (HDI) on the alignment
    to estimate the groups, scores, and depths for an observed                                                    is [0.46, 0.82], which firmly excludes the parallel hierarchy
    network by Monte Carlo sampling. In the independent                                                           hypothesis α = 0, strongly implying that rank and group
    case α = 0, the values we find are exactly those that we                                                      membership are linked in this system.
    would get by independently fitting the stochastic block                                                           This link could have a variety of root causes. The
    model and Bradley-Terry model. As the inferred coupling                                                       highest ranked group in our analysis consists exactly
    increases, however, the model starts to leverage the group-                                                   of the nine countries of the South American Football
    rank link. For example, if a sports team plays in a high-                                                     Confederation (CSF), the governing body of international
    level group that consists of strong teams, the model can                                                      football on the South American continent. CSF is the
    infer that the team is likely itself strong without observing                                                 oldest confederation in FIFA (the world governing body)
    so many of its matches. By making such connections,                                                           and the nine countries share a long history and culture
    the joint model can recover underlying group and rank                                                         in the game. Our model finds these countries to be
    structure beyond what independent analyses can achieve.                                                       consistently strong. Other continents and confederations
                                                                                                                  include teams with wider ranges of ability. For example
                                                                                                                  the model splits the Asian Football Confederation (AFC)
    Results                                                                                                       into two skill tiers of higher- and lower-ranked teams. This
   In this section we give example applications of our                                                            appears to be primarily the result of a tiered qualification
   methods to a range of networks, including both synthetic                                                       structure, wherein low-ranked teams are excluded from the
   (i.e., computer-generated) examples and real-world exam-                                                       later qualification rounds and therefore have a distinctively
   ples from three different domains: a network of sports                                                         different pattern in the opponents they play.
   competition in international soccer, a network of citations                                                        By modeling the link between rank and group mem-
   between journals, and a set of networks of friendships                                                         bership, our approach not only provides a quantitative
   among students in US high schools.                                                                             measure of alignment, it also sharpens our assessment of
                                                                                                                  the underlying ranks and groups. Figure 7 compares the
                  Figure 5 shows a first demonstration of
    Synthetic tests.                                                                                              scores assigned by the standard, hierarchy-only Bradley-
    our methods using synthetic test networks. In this test,                                                      Terry model with those from our group-aware model, and
    we generate networks with known groups, ranks, and                                                            we find that they differ considerably for many teams.
    coupling by sampling from our joint model itself. These                                                       For example, the hierarchy-only model infers that New
    simulated networks all share the same number of nodes,                                                        Caledonia and Czechia have similar strength, and so

                                                                                                              5

         A                       World Cup 2026 qualifier
                                 Non-qualifier
                        6


                        4


                        2
   si (team strength)




                        0                                                                                                                                      S. America
                                                                                                                                                           N. America
                                                                                                                                    Europe II        Europe I
                        2
                                                                                        Africa I Asia I
                                                                                Caribbean I
                                                               Africa III Africa II
                        4                                                              B
                        6                            Oceania
                                           Asia II
                            Caribbean II
                        8


Fig. 6. Groups and ranks of national football teams inferred from qualifying matches played in the run up to the 2026 World Cup. (A) Vertical position indicates team
strength and error bars extend one posterior standard deviation above and below the mean. Horizontal bands and color indicate inferred groups, labeled by predominant region.
The overall hierarchy has a depth [and 90% HDI] of σt = 4.33 [3.21, 5.46] score tiers, of which a variance fraction α = 0.63 [0.46, 0.82] is attributable to group membership.
(B) World map of countries colored by inferred group, with the network overlayed.



predicts that a match between them would be a toss-
up. The coupled model, on the other hand, recognizes
that some teams play only weak opponents and demands                                                            6
stronger evidence before crediting such teams with high                                                                 WC 2026 qualifier
ability. Thus in this case it penalizes New Caledonia                                                                   Non-qualifier
                                                                                                                4
                                                                                                                                     re) ent

for performing well only within the weak Oceanic region,
                                                                                                                                  sco nd



and gives Czechia the benefit of the doubt for performing
                                                                                                                                es pe
                                                                                                                             ais de




poorly against a stronger European cohort. Accounting
                                                                                                                          p r in




                                                                                                                2
                                                                                          Coupled model score



                                                                                                                        ou d >




for these group effects, the coupled model places Czechia
                                                                                                                    (gruple




a full 3.5 score tiers above New Caledonia, giving it a 97%
                                                                                                                     co




chance of winning a direct contest.
   To test whether the coupled model’s rankings do
                                                                                                                0
in fact improve predictions, we compare it with the
                                                                                                                2
                                                                                                                                                                  re) nt

independent model using cross-validation tests in which
                                                                                                                                                               sco nde



some matches are held out from the data set and we
                                                                                                                                                           ers epe




attempt to predict their outcomes using the model.
                                                                                                                                                         ow nd




                                                                                                                4
                                                                                                                                                      pl i




Considering the 1641 qualifying matches that resulted
                                                                                                                                                   ou d <
                                                                                                                                                (gr uple




in a decisive outcome (i.e., not a draw), we find that
                                                                                                                                                 co




leave-one-out cross-validation favors the coupled model
in both accuracy (77.8% vs. 77.2%) and log-likelihood                                                           6
(−0.446 vs. −0.457; Table 1). Because the coupled model
differs only in incorporating the group component, this                                                               6         4         2      0         2         4     6
advantage reflects solely the payoff of exploiting the group-
rank coupling.
                                                                                                                               Independent model score
   As a blind test of our approach, we have also used it                                       Fig. 7. Differences in team strengths inferred using the independent (Bradley-
to predict the outcomes of the knockout matches that                                           Terry) model and the coupled model of this paper. New Caledonia and Czechia
comprised the main event of the 2026 World Cup, none of                                        have similar score within the independent model but different scores in the coupled
which were used in fitting the model. Of the 32 knockout                                       model because New Caledonia plays in a weak Oceanic group while Czechia plays in
                                                                                               a strong European group.
matches, the teams favored by the coupled model won 25.
By comparison, the teams favored by the independent
model won only 22. Betting markets provide a different


                                                                                      6

Table 1. Predictive performance of the coupled and independent                            asymmetry of citation flows: if journal A often cites
models compared with betting market odds for the knockout matches
in the main event of the 2026 World Cup, and leave-one-out cross-
                                                                                          journal B but B rarely cites A, we infer that B outranks
validation results on 1641 decisive qualifying matches, quantified by                     A, as if B beat A in a sports match.
accuracy and mean log-likelihood.                                                            We apply our model to data from 2019–2023 on
                                                                                          citations among 80 highly-cited scientific journals of that
                                  Knockout (m = 32)          LOO CV (m = 1641)            period (31), finding 17 groups, mostly defined along
                                  Accuracy   Log-lik.        Accuracy   Log-lik.          disciplinary lines. Figure 8 shows the groups in the form
              Coupled                25/32       −0.429          77.8%       −0.446       of a chord diagram, along with the inferred ranks of the
              Independent            22/32       −0.490          77.2%       −0.457       journals.
              Betting market         24/32       −0.483              —           —           The complete hierarchy has a total depth of σt = 1.46
                                                                                          tiers with a credible interval of [1.10, 1.78]. This means
                                                                                          that a typical pair of journals is separated by a score
                                                                                          difference of 1.46 and about four citations flow from the
kind of benchmark: their predictions are based on human
                                                                                          lower- to the higher-ranked journal for every one that flows
judgment rather than machine learning and incorporate
                                                                                          in the reverse direction. Groups and ranks are strongly
a lot of information not included in our model, such as
                                                                                          aligned with an estimated α = 0.67, meaning 67% of the
rosters, match-ups, and injuries (28). For the World Cup,
                                                                                          variation in status is accounted for by group membership.
the teams favored by the market won 24 of the 32 knockout
                                                                                          The credible interval is [0.50, 0.83], firmly excluding the
matches, a slightly worse prediction than the coupled
                                                                                          uncoupled case α = 0 and providing strong evidence of a
model, and the model also produces a higher log-likelihood
                                                                                          coupling between community and hierarchy.
on average than the market (−0.429 vs. −0.483). With
                                                                                             The highest ranked group in the network consists of
just 32 matches in the knockout rounds, these differences
                                                                                          leading multidisciplinary journals such as Science and
can only be suggestive, but they do demonstrate that a
                                                                                          PNAS, followed by groups of physics and astronomy
model using only match outcomes but allowing for group
                                                                                          journals. Within groups, the ranges of inferred scores
structure can have comparable performance to prediction
                                                                                          vary considerably. Journals in the life sciences groups, for
methods that incorporate much richer information.
                                                                                          instance, have wide within-group variation, implying a
Journal citations.For our next example we consider a                                      steep hierarchy within those fields, whereas the astronomy
network of citations between scientific journals. Journals                                and physics journals cluster more tightly, consistent with
vary in both discipline and prestige, and both are revealed                               a pattern of greater reciprocal citation among them. The
in the citations exchanged between them (29, 30). Based                                   lowest ranked groups are open-access journals.
on these citations, our model is able to group journals                                      The physics and astronomy journals have high status
into subject-area categories and read status from the                                     because journals in lower ranked groups cite them more


         A                         B   Low rank
                                                groups
                                                          High ra
                                                                 nk g
                                                                     rou
                                                                        ps

                         2




                         1
   si (journal status)




                         0
                                                                                                                            Multidisc. I
                                                                                                                       Astronomy
                                                                                                                      Physics
                                                                                                                Multidisc. II
                                                                                                            Chemistry
                         1                                                                     Life sciences I
                                                                                      Materials I
                                                                                Chem. eng.
                                                                          Environment I
                                                                     Energy I
                                                         Life sciences II
                                                  Environment II
                                               Energy II
                         2               Engineering
                                         Food
                                 Materials II
                             Molecular
Fig. 8. Groups and ranks of journals inferred from citation flows between them (2019–2023). (A) 80 journals plotted vertically by status and horizontally by group, with
groups labeled by predominant discipline. The hierarchy has overall depth σt = 1.46 [1.10, 1.78], of which a variance fraction α = 0.67 [0.50, 0.83] is attributable to group
membership. (B) Chord diagram of citation flows between inferred groups (colored as in A), ordered by rank clockwise from the top. Chords are colored by the group receiving
citations, and their width represents citation volume. Lower ranked groups largely cite higher ranked groups and receive few citations in return.



                                                                                      7

     A 10                                                                B5                           67 high schools            C 10




                                                                 b (between-group depth)
                                                                                           4
      si (student status)   5                                                                                                                          5




                                                                                                                                 si (student status)
                                                                                           3
                            0                                                                                                                          0
                                                                                           2

                                                                                           1
                            5                                                                                                                          5
                                                                                           0
                                                                                               0        1        2      3
                       10                                                                          w (within-group depth)                         10
Fig. 9. Groups and ranks in 67 US high schools. (A) An 458 student school with ranks shown vertically and seven horizontal groups. Overall depth is σt = 5.72 [3.48, 7.85],
a variance fraction α = 0.85 [0.72, 0.96] of which is attributable to social group. (B) Between-group depth σb vs. within-group depth σw across all 67 schools. Circular
contours of constant total depth σt and radial lines of constant α are indicated with dashed lines. The schools in panels A and C are highlighted. (C) A 1487 student school with
similar within-group depth to panel (A) but smaller between-group depth, resulting in lower overall stratification: σt = 2.46 [2.08, 2.80], α = 0.33 [0.16, 0.49].



than they are cited in return. Stigler (32) has conjectured                                                     rank within groups is similar in this case to that of
that more theoretical fields enjoy higher status than                                                           the smaller school, with a within-group depth of σw =
applied fields, describing it as an export of intellectual                                                      2.00 [1.81, 2.19], but between-group variation is far less,
influence from theory to applications and interpreting                                                          with a between-group depth of only σb = 1.41 [0.85, 1.92].
ranks as “export scores” that quantify the phenomenon.                                                          This means that α = 0.33 [0.16, 0.49] and the groups
Our model extends this idea by allowing scores to cluster                                                       account for only 33% of the total variation in rank,
by field and by quantifying the overall alignment.                                                              closer to the “parallel hierarchy” end of the spectrum
                                                                                                                in Fig. 1. More details on these analyses are provided
Friendship nominations. For our last example application                                                        in the Supplemental Information, along with studies of
we look at friendship networks of school students. We                                                           hierarchy and community in animal social networks.
study networks of friend nominations among students at
67 US high schools, taken from the National Longitudinal
                                                                                                                Discussion
Study of Adolescent to Adult Health (the “AddHealth”
study) (20). These networks consist of directed connec-                                                         Community and hierarchy in networks are usually studied
tions indicating which students identified which others as                                                      as separate features. In this paper we have introduced
friends in surveys. Although we might think of friendship                                                       a model that allows us to infer both simultaneously
as a mutual relationship, it turns out that about a third                                                       and quantify the degree to which they are aligned. We
of the friendship nominations are not reciprocated. We                                                          summarize the alignment with a single number, the share
interpret these asymmetric relationships as evidence of                                                         of rank variation that lies between groups rather than
status imbalance (33, 34): if student A names student B                                                         within them. This alignment coefficient tells us the extent
as a friend but B does not name A, we infer that B holds                                                        to which group members’ ranks are tightly concentrated,
higher social standing than A, as if B had beaten A in                                                          so that group membership tells us about individual rank,
some kind of social contest. If B does reciprocate and                                                          or, conversely, whether group members span the full range
names A, we interpret the contest as a tie, reflecting                                                          of ranks, so that each group resembles the network as a
similar status between the two students.                                                                        whole.
    Our model identifies a clear hierarchy within these net-                                                       We present three example applications of our model,
works as well as significant community structure, groups                                                        to international football matches, citation networks, and
of students who preferentially name each other as friends.                                                      friendship groups in high schools. Across all three we
Figure 9A shows an example of the group/hierarchy                                                               observe a strong link between community and rank. In
structure in a school of 458 students with 12 inferred                                                          previous work, sociologists and ecologists have separately
groups. Within each group the variation in rank is modest,                                                      theorized about how such a link could affect the stability
with an average within-group depth of σw = 2.11 tiers                                                           of a system. Engineers have gone one step further and
with credible interval [1.72, 2.50]. Between groups, by                                                         explicitly incorporated this link into electricity market
contrast, there is substantial variation, with a between-                                                       design. In closing, we briefly discuss these ideas and how
group depth of σb = 5.28 [2.80, 7.58]. This results in an                                                       they relate to our work.
alignment of 0.85 [0.72, 0.96], meaning that the groups                                                            Sociologists have argued that that inequality has
account for about 85% of the total variation in student                                                         different consequences when it falls between groups rather
status, putting this school near the fully aligned end of the                                                   than within them. In the former case, relationships
spectrum in Fig. 1 where rank is completely determined                                                          between groups are impeded (35, 36) and inequality can
by group membership.                                                                                            become more durable (37). Empirical evidence for this
    Figure 9C shows a contrasting school consisting of                                                          hypothesis, however, is based on groups defined externally
1487 students in 16 inferred groups. The variation in                                                           by the analyst, for example based on race, gender, or

                                                                                                            8

citizenship, and on quantification of rank in terms of                                                     on electrical grids, for instance, has explored ways of
empirical attributes like income or occupation (38–40).                                                    partitioning networks into communities whose members
Our framework, by contrast, uses groups and hierarchies                                                    have complementary energy production and consump-
inferred directly from actual interactions, and summarizes                                                 tion profiles, with the aim of improving efficiency and
their alignment in a number that can be compared across                                                    resilience (45, 46).
contexts. The two schools in Figure 9, for instance,                                                          In summary, networks can exhibit multiple forms of
have within-group hierarchies of similar depth, yet group                                                  organization simultaneously, and how these forms intersect
membership accounts for 85% of the variation in status                                                     may be as consequential as their individual properties.
in one and 33% in the other.                                                                               The methods developed here provide a way to characterize
   Ecologists make related arguments about food webs,                                                      such intersection, opening up new possibilities for studying
but here a stronger link between rank and group implies                                                    its origins and consequences across a wide range of
less stability not more. In food webs rank corresponds                                                     systems.
to trophic level and communities are sets of species that
feed mostly on one another. These communities may form
parallel pathways, mixing species from different trophic                                                   Data, Materials, and Software Availability. Supplemental Information for
levels, or they may be stacked such that most interaction                                                  this article is available online. The methods and algorithms described
                                                                                                           in this work are implemented in a Python/R/C++ package available for
occurs among organisms at similar trophic levels (41).                                                     download at https://github.com/maxjerdee/community-hierarchy. Apart
The latter implies a stronger link between community                                                       from the AddHealth example (20), copies of the data sets are also available
and rank, and it has been theorized that this makes the                                                    in the same repository.
system more fragile (42–44), although this claim has not
been empirically tested (42). Our model offers a more
direct way to quantify the coupling, facilitating systematic                                               ACKNOWLEDGMENTS. The authors thank Justin Weltz, Izabel Aguiar,
                                                                                                           and Brennan Klein for useful discussions. This work was supported in
comparisons across food webs or related domains.                                                           part by the US National Science Foundation under grant DMS–2404617
   Engineers have taken the community-hierarchy link                                                       (MEJN) and by computing resources provided by the Advanced Research
further, incorporating it into system design. Research                                                     Computing initiative at the University of Michigan.


 1. MC González, HJ Herrmann, J Kertész, T Vicsek, Community structure and ethnic preferences            22. I Hamilton, NG Tawn, D Firth, The many routes to the ubiquitous Bradley–Terry model. Stat.
    in school friendship networks. Phys. A: Stat. mechanics its applications 379, 307–316 (2007).              Sci. (2025) In press. arXiv:2312.13619.
 2. AN Langville, CD Meyer, Who’s #1? The Science of Rating and Ranking. (Princeton University             23. TAB Snijders, RJ Bosker, Multilevel Analysis: An Introduction to Basic and Advanced Multilevel
    Press), (2012).                                                                                            Modeling. (Sage, London), 2nd edition, (2012).
 3. T Shary, Generation Multiplex: The Image of Youth in Contemporary American Cinema.                     24. M Jerdee, A Kirkley, MEJ Newman, Normalized mutual information is a biased measure for
    (University of Texas Press, Austin), (2002).                                                               classification and community detection, Preprint arxiv:2307.01282 (2023).
 4. FIFA, FIFA statutes (Fédération Internationale de Football Association) (2024) Art. 22.              25. A Decelle, F Krzakala, C Moore, L Zdeborová, Inference and phase transitions in the detection
 5. PW Holland, KB Laskey, S Leinhardt, Stochastic blockmodels: First steps. Soc. Networks 5,                  of modules in sparse networks. Phys. Rev. Lett. 107, 065701 (2011).
    109–137 (1983).                                                                                        26. E Mossel, J Neeman, A Sly, Reconstruction and estimation in the planted partition model.
 6. B Karrer, MEJ Newman, Stochastic blockmodels and community structure in networks. Phys.                    Probab. Theory Relat. Fields 162, 431–461 (2015).
    Rev. E 83, 016107 (2011).                                                                              27. M Jürisoo, International football results from 1872 to 2026
 7. MA Riolo, GT Cantwell, G Reinert, MEJ Newman, Efficient method for estimating the number                   (https://github.com/martj42/international results) (2026) Accessed October 13, 2026.
    of communities in a network. Phys. Rev. E 96, 032310 (2017).                                           28. Pinnacle, World Cup 2026 knockout stage odds (https://www.pinnacle.com) (2026) Accessed
 8. TP Peixoto, Nonparametric Bayesian inference of the microcanonical stochastic block model.                 via OddsPortal (https://www.oddsportal.com), July 18, 2026.
    Phys. Rev. E 95, 012317 (2017).                                                                        29. M Rosvall, CT Bergstrom, Maps of random walks on complex networks reveal community
 9. E Zermelo, Die Berechnung der Turnier-Ergebnisse als ein Maximumproblem der                                structure. Proc. Natl. Acad. Sci. USA 105, 1118–1123 (2008).
    Wahrscheinlichkeitsrechnung. Math. Zeitschrift 29, 436–460 (1929).                                     30. C Varin, M Cattelan, D Firth, Statistical modelling of citation exchange between statistics
10. RA Bradley, ME Terry, Rank analysis of incomplete block designs: I. The method of paired                   journals. J. Royal Stat. Soc. Ser. A 179, 1–63 (2016).
    comparisons. Biometrika 39, 324–345 (1952).                                                            31. J Priem, H Piwowar, R Orr, OpenAlex: A fully-open index of scholarly works, authors, venues,
11. M Weber, Economy and society: A new translation. (Harvard University Press), (2019).                       institutions, and concepts. arXiv preprint arXiv:2205.01833 (2022).
12. F Parkin, Strategies of social closure in class formation in The social analysis of class              32. SM Stigler, Citation patterns in the journals of statistics and probability. Stat. Sci. 9, 94–108
    structure. (Routledge), pp. 1–18 (2018).                                                                   (1994).
13. ED Strauss, KE Holekamp, Social alliances improve rank and fitness in convention-based                 33. MT Hallinan, WN Kubitschek, The effects of individual and structural characteristics on
    societies. Proc. Natl. Acad. Sci. 116, 8919–8924 (2019).                                                   intransitivity in social networks. Soc. Psychol. Q. 51, 81–92 (1988).
14. ML East, et al., Maternal effects on offspring social status in spotted hyenas. Behav. Ecol. 20,       34. B Ball, MEJ Newman, Friendship networks and social status. Netw. Sci. 1, 16–30 (2013).
    478–483 (2009).                                                                                        35. PM Blau, A macrosociological theory of social structure. Am. J. Sociol. 83, 26–54 (1977).
15. R Hoffmann, LC Ging, B Ramasamy, The socio-economic determinants of international soccer               36. PM Blau, Inequality and Heterogeneity: A Primitive Theory of Social Structure. (Free Press,
    performance. J. Appl. Econ. 5, 253–272 (2002).                                                             New York), (1977).
16. TP Peixoto, Ordered community detection in directed networks. Phys. Rev. E 106, 024305                 37. C Tilly, Durable Inequality. (University of California Press, Berkeley), (1998).
    (2022).                                                                                                38. PM Blau, JE Schwartz, Crosscutting Social Circles: Testing a Macrostructural Theory of
17. L Santi, N Friel, The Bradley-Terry stochastic block model, Preprint arxiv:2511.03467 (2025).              Intergroup Relations. (Academic Press, Orlando, FL), (1984).
18. L Santi, N Friel, P De Blasi, Ordering stochastic block models via prior transitivity. arXiv           39. D Tomaskovic-Devey, D Avent-Holt, C Zimmer, S Harding, The categorical generation of
    preprint arXiv:2606.22148 (2026).                                                                          organizational inequality: A comparative test of Tilly’s durable inequality. Res. Soc. Stratif.
19. M Jerdee, MEJ Newman, Luck, skill, and depth of competition in games and social hierarchies.               Mobil. 27, 128–142 (2009).
    Sci. Adv. 10, eadn2654 (2024).                                                                         40. CL Ridgeway, EH Boyle, KJ Kuipers, DT Robinson, How do status beliefs develop? the role of
20. JR Udry, PS Bearman, KM Harris, National Longitudinal Study of Adolescent Health (1997)                    resources and interactional experience. Am. Sociol. Rev. 63, 331–350 (1998).
    This research uses data from Add Health, a program project directed by Kathleen Mullan                 41. B Gauzens, E Thébault, G Lacroix, S Legendre, Trophic groups and modules: Two levels of
    Harris and designed by J. Richard Udry, Peter S. Bearman, and Kathleen Mullan Harris at the                group detection in food webs. J. Royal Soc. Interface 12, 20141176 (2015).
    University of North Carolina at Chapel Hill, and funded by grant P01–HD31921 from the                  42. P Eskuche-Keith, SL Hill, P Hollyman, ML Taylor, EJ O’Gorman, Trophic structuring of
    Eunice Kennedy Shriver National Institute of Child Health and Human Development, with                      modularity alters energy flow through marine food webs. Front. Mar. Sci. 9, 1046150 (2023).
    cooperative funding from 23 other federal agencies and foundations. Special acknowledgment             43. DB Stouffer, J Bascompte, Compartmentalization increases food-web persistence. Proc. Natl.
    is due Ronald R. Rindfuss and Barbara Entwisle for assistance in the original design.                      Acad. Sci. 108, 3648–3652 (2011).
    Information on how to obtain the Add Health data files is available on the Add Health website          44. N Rooney, K McCann, G Gellner, JC Moore, Structural asymmetry and the stability of diverse
    (https://www.cpc.unc.edu/addhealth). No direct support was received from grant                             food webs. Nature 442, 265–269 (2006).
    P01–HD31921 for this analysis.                                                                         45. S Xie, et al., Discovering communities for microgrids with spatial-temporal net energy. J. Mod.
21. TP Peixoto, Nonparametric weighted stochastic block models. Phys. Rev. E 97, 012306                        Power Syst. Clean Energy 7, 1536–1546 (2019).
    (2018).                                                                                                46. H Zhang, M Peng, P Palensky, Intentional islanding method based on community detection for
                                                                                                               distribution networks. IET Gener. Transm. & Distribution 13, 30–36 (2018).




                                                                                                       9

