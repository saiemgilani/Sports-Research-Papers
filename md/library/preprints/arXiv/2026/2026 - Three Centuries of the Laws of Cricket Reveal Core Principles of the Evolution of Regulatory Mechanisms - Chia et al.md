<!-- source: library/preprints/arXiv/2026/2026 - Three Centuries of the Laws of Cricket Reveal Core Principles of the Evolution of Regulatory Mechanisms - Chia et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.05586 -->
<!-- authors: Daniel Chia, Hyejin Youn, Jonny Singer, Dawoon Jeong, Chris Kempes, C. Brandon Ogbunugafor, Geoffrey B. West, James Holehouse -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Three Centuries of the Laws of Cricket Reveal Core Principles of the Evolution of Regulatory Mechanisms

                                                     Three Centuries of the Laws of Cricket Reveal Core Principles of the
                                                                    Evolution of Regulatory Mechanisms
                                                           Daniel Chia,1 Hyejin Youn,2, 3 Jonny Singer,4 Dawoon Jeong,5, 6 Chris Kempes,2
                                                           C. Brandon Ogbunugafor,2, 7, 8 Geoffrey B. West,2, 9 and James Holehouse2, 10, ∗
                                                                               1
                                                                                 Carnegie Mellon University, Pittsburgh, PA, USA.
                                                                                    2
                                                                                      Santa Fe Institute, Santa Fe, NM, USA.
                                                                3
                                                                  Graduate School of Business, Seoul National University, Seoul, South Korea.
                                                                         4
                                                                           Marylebone Cricket Club, Lord’s Cricket Ground, London, UK.
                                                                      5
                                                                        Department of Sociology, University of Chicago, Chicago, IL, USA.
                                                                            6
                                                                              Knowledge Lab, University of Chicago, Chicago, IL, USA.
                                                         7
                                                           Department of Ecology and Evolutionary Biology, Yale University, New Haven, CT, USA.
                                                                    8
                                                                      Department of Anthropology, Yale University, New Haven, CT, USA.
                                                                                    9
                                                                                      Department of International Development,
                                                                    The London School of Economics and Political Science, London, UK.
                                                            10
                                                               School of Biology, Washington University in St. Louis, St. Louis, Missouri, USA.
                                                                                               (Dated: July 8, 2026)
arXiv:2607.05586v1 [physics.soc-ph] 6 Jul 2026




                                                      Rules, regulations, and regulatory systems are central to societies, institutions, and organisms, yet
                                                      surprisingly little is known about their evolution over long timescales. The Laws of Cricket, the
                                                      world’s second most popular sport, offer a unique insight into this fundamental question. Their
                                                      268-year history constitutes the longest continuous rule-set record yet assembled. Our quantitative
                                                      analysis reveals generic features including rule-book size growing exponentially in time but scaling
                                                      sublinearly with matches played; new situations stimulate new rules, but at a decelerating rate;
                                                      regulatory structures exhibit abrupt phase transitions, increasing rule specificity, interconnectivity
                                                      and complexity with central rules shifting from gameplay to officiating. These provide a framework
                                                      for understanding how governance evolves from simple collections of rules to complex regulatory
                                                      architectures across social, legal, and biological domains.




                                                                                             INTRODUCTION

                                                 Sports rules are archetypal rule systems. From an early age, sports provide many people with their first
                                                 encounter with formal systems of rules, whether by inventing games of their own or by playing games
                                                 governed by established regulations. While the importance of rules and regulations in human society
                                                 is widely acknowledged [1], relatively little is known about the evolution of regulatory mechanisms
                                                 starting from simple lists of rules to the highly complex interconnected rule systems that govern society
                                                 today. In this study, we explore the evolution of the Laws of Cricket—the world’s second most popular
                                                 spectator sport—across more than 268 years of written Laws. To our knowledge, this represents one
                                                 of the longest continuous records of regulatory evolution available for quantitative study, spanning a
                                                 longer period than comparable datasets from team sports, legal codes, and gene-regulatory systems.
                                                 As a point of contrast, the original Laws of Cricket predate the Industrial Revolution by around 20
                                                 years, the US Constitution by 37 years, and the first edition of the United States Code (US Code) by
                                                 174 years. In short, the Laws of Cricket provide an unusually rich baseline dataset to understand the
                                                 evolution of rules and regulations.
                                                    From its inception to the present day, the Laws of Cricket have always been centered around pro-
                                                 moting competitive, safe, and fair play, even though the cultural environment the sport exists in has
                                                 changed substantially. That is, the fundamental purpose of the Laws of Cricket has not changed.



                                                 ∗ jamesholehouse1@gmail.com

                                                                                                                      2




                                                                                                             Time




FIG. 1: Overview of landmark events and summary of long-run trends in cricket rule sets from the
dataset. For definitions of rules, Laws, depth, and leaves, please see the glossary in Box 1. Top: Timeline highlighting
major developments in the game of cricket and key changes to its rules. Bottom left: Number of Laws (red) and
average structural depth (blue), plotted against year. Bottom right: Total word count (red) and number of leaves
(blue), also plotted against year on a logarithmic y-axis.




Conveniently for the consistency of the dataset, the Laws of Cricket have for last 239 years been in-
stituted by the same governing authority, the Marylebone Cricket Club. In Figure 1 we summarize
the timeline of the Laws of Cricket, including the evolution of key rule set statistics in time (see Box
1 for definitions of key terms). Compared to other regulatory codes such as the US Code, a greater
fraction of rule evolution in cricket is driven by endogenous processes within the system of the game
and its rules: the effects that rule changes have on the game, and conversely the way that changes in
gameplay compel certain adjustments to the rules. Sports arise naturally across all human cultures
and civilizations, and for many sports their player base also spans national and cultural boundaries.
This ubiquity makes sports a well-placed system for insight into the evolution of model regulatory
systems.
   More broadly, regulation is ubiquitous across both social and biological systems. In social systems,
regulations are encoded in codified lists of rules [1] and enforced by a diverse array of lawyers, tax
officials, law enforcement, and judges. In contrast, gene-regulatory networks implement regulation via
circuits of interacting genes [2], facilitated by transcription factors, regulatory RNAs, and regulatory
architecture such as chromatin and insulator proteins [3]. In short, codified rules and gene-regulatory
circuits constitute regulatory architectures that constrain and coordinate social and biological pro-
cesses, respectively. In turn, social environments create pressures on the social processes that occur
within them, thus driving change in their codified rules; ecologies create pressures on the organisms

                                                                                                              3

within them, driving change in their gene circuits [1, 2, 4–8]. Thus, regulatory evolution is driven by
a feedback loop between a system, its external environment and the regulatory architecture through
which it is governed.

   Box 1: Glossary

   Rule book: The set of laws/rules comprising the game of cricket for a given year. We also refer to
   the rule book as the Laws of Cricket for a given year (the terminology used by the rule makers) and
   the rule set.
   Rule: A paragraph of text from a cricket rule book that corresponds to a leaf in the tree diagram
   representing rule book structure. Rule makers refer to this as a clause, and we may also refer to rules
   as leaves in the context of the rule tree. See Figure 3 for more details.
   Law: The highest-order category in the rule book. Laws categorize the most important distinctions in
   the rule book. “Law” by convention is always capitalized. See Figure 3 for more details.
   Rule book structure: The tree structure containing the laws, structural nodes, and rules for a rule
   set in a given year. For examples, please see Figures 3 and 4. We also refer to the rule book structures
   as rule trees given their inherent tree structures.
   Rule depth: The number of nested levels a rule inhabits in the rule book. For example, Rule 2.3.1.4
   has depth 4 (root nodes of rule book year has depth 0).
   Cross reference: When a rule cites the information contained in another rule. For examples, please
   see scanned images of the rule books in Figure 4.
   Interdependency network: The weighted and directed network formed for all the the cross references
   of rules in a given year, coarse grained to the level of Laws. For examples please see the top row of
   Figure 6.


   The roadblocks to constructing universal frameworks of rule evolution range from the theoretical
to the methodological. The first set of roadblocks are theoretical. There is a tendency to study
individual rule systems in silos, instead of viewing them as a collective body of rule systems that
might share structural universalities. For example, individual studies have looked at the evolution of
internet protocol [9], rules in Stanford University [6], sports rules [10], and labor governance rules [11].
Because of the emphasis on drawing findings about specific systems rather than the dynamics of rules
themselves, these studies are more qualitative than quantitative in nature. It is worth noting a couple
of exceptions: (i) on the societal level, Katz and colleagues conducted quantitative analyses of the US
Code [5, 12, 13]; (ii) on the biological level there is work on the scaling of regulatory genes with respect
to genome size [14]—scaling principles that have recently been extended to generic bureaucracy scaling
and growth [15, 16].
   The second set of roadblocks lie in the lack of rule set data presenting the complete evolution of a
regulatory system from simple beginnings. While many rule sets exist in hardcopy form, it is usually
only the more recent versions of rule sets that exist in softcopy form and are thus readily amenable to
computational analysis. Additionally, across social systems, focus is often on the state of the law as it
currently stands, or else case studies of how particular aspects of the law change in time. Generally,
the focus is not on how the structures across all of the law changes through time (with refs. [5, 17]
being of the few exceptions to this). Herein, we address this issue by constructing a machine-readable
version of the Laws of Cricket through the centuries that was previously only available in hardcopy—
constituting one of longest timespan rule sets digitally recorded (268 years). By constructing trees of
rule book structures, we can define rules consistently as nodes in a tree, a definition independent of
semantics and which extends across other unrelated rule sets such as the US Code.
   This article explores four key theoretical questions using longitudinal data from the Laws of Cricket:
(1) How does rule book size scale with the exposure to novel scenarios? While analogous questions
have been addressed for some biological and social systems [14, 15], the mechanistic-scaling of rule sets
remains relatively unexplored. (2) How is the specificity, or depth, of individual rules changing over
time? Building on qualitative distinctions between “thick” and “thin” rules [1], we develop metrics
to quantify the specificity of rules in a rule set using trees. (3) How does rule-book structure change
over time? Using rule trees as models of hierarchical organization, we identify phase transitions in the
structure of the Laws of Cricket. (4) Do rules become increasingly interdependent as rule books evolve?

                                                                                                       4

We show that individual laws in the game of cricket are becoming increasingly interdependent, and
that the laws considered to be the most central to the game have changed qualitatively in time: from
laws centered around gameplay to laws more centered around the spirit of the game. In summary, our
study uses the extensive dataset of the Laws of Cricket to provide a quantitative analysis of how the
complexity of rules evolves over time, shedding light on the principles of regulatory evolution.


                                              RESULTS

The results that follow examine multiple dimensions of rule-book evolution and are therefore necessarily
technical in places. To aid readers primarily interested in the broader implications of the study, we
begin with a summary of the principal findings, i.e., the core principles of the evolution of regulatory
mechanisms:

   1. While rules grow exponentially in time, the size of the rule books—measured in terms of number
      of rules or words in the rule book —scales as a sublinear power-law with the number of matches
      that have been played. This implies that as more matches are played the rate of rule addition
      per game decreases. This indicates that discovering novel ways to break the rules of the game
      becomes more difficult as rule books evolve. See Figure 2.

   2. While the size of the rule books is a relatively smooth function of the number of matches played
      (and time), the structures inherent to the rules have phase transitions in time. These phase tran-
      sitions represent reorganizations of the rule sets into deeper and more regular structures. The
      process of reorganization is driven by the recategorization of important coarse-grained aspects
      of the game (Laws) and the branching of individual rules into more fine-grained categories. Nec-
      essarily, individual rules admit thinner as opposed to thicker characteristics (using the language
      of ref. [1]). See Figures 4 and 5.

   3. As rule books grow in size, individual rules become increasingly interdependent and cite one
      another. Individual rules then become dependent on other rules, and individual aspects of
      gameplay become dependent on multiple connected rules. This indicates that rule book evolution
      naturally leads to more pleiotropy in the relationship between the sport as played (akin to a
      phenotype), and the rules in the rule book (akin to a genotype). See Figure 8.

   4. The themes of the most central Laws in the rule books exhibit a systematic shift in time. At
      the initial stages of rule interdependence, the most central Laws of the game were related to
      gameplay. However, as the rule sets evolve, the most important Laws increasingly center around
      aspects of the game related to officiating. This indicates a general trend for increasingly central
      rules to concern the governance and administration of the game itself. See Figures 9 and 11.

Readers primarily interested in the broader implications of these findings should proceed directly to
the Discussion, while readers interested in the details of the analyses should continue below.


                                  Text-based measures of evolution

Fundamentally, the rules and laws of social systems are in the semantics of passages that make up
the rule books. Although in later sections we focus on the structures of the rules in the rule books,
an important starting point looks at the basic word-statistics and semantics of the Laws of Cricket,
which can be thought of as the genetic code governing how the sport is played. Text-based measures
have been used extensively in computational analysis to understand the semantic, syntactic and lexical
patterns of texts. For example, Zipf-Mandelbrot fits have been widely observed to approximate the
rank-frequency distributions across a multitude of languages [18–21], and their parameters have been
used to capture shifts in morphological structure in languages [22] and to measure lexical diversity and
standardization in scholarly titles [23].

                                                                                                                    5

  We can use these text-based measures to answer a number of questions of interest. For example, a
common criticism of bureaucracies is that they grow to become encumbered by excessive and restrictive
rules. We are interested in investigating whether the cricket rule sets exhibit such a growth trajectory.
Whether the Laws of Cricket do suffer from regulatory bloat can be seen from how the rule books
grow in time. We are also interested in whether cricket rule sets are becoming more systematized and
formalized in time, as these are traits of bureaucratization [24, 25]. As we observe the trends over
these various measures, we also can develop a sense of whether the changes to the cricket rule sets are
gradual or sudden, and thus whether distinct phases and phase transitions exist across the dataset, as
well as whether the rule sets evolve in the direction of granting discretion or constraining discretion
over these distinct phases. Figure 2 summarizes the main results of our textual analysis.

               (a)                             (b)                                (c)




               (d)                             (e)                                (f)
                            1902
                                                                                                        1968
                                                                                                 1939




                              +0.14

                                                                                        1902
                                                                                                           -10%


                                                                                               1932
                            1900




                                                                                        1900
                                                                                                          1980




FIG. 2: Longitudinal text-based analyses of the Laws of Cricket. (a) Cumulative matches played against year
displaying an exponential in time, using match data from the ESPNCricInfo database across all men’s formats of
cricket [26], with R2 = 0.943. Generally, the number of matches played is a more informative independent variable
than time, and where possible we use this as the independent variable to assess aspects of rule change. This choice
reflects the hypothesis that rule creation and revision respond to the outcomes and experiences generated by matches
played under the existing rule set. (b) Number of words in the rule set against cumulative matches played, R2 = 0.935.
Over 268 years, the Laws of Cricket have had a 36-fold increase. (c) Number of unique words in the rule set over
cumulative matches played, R2 = 0.837. Notice that both number of words and number of unique words grow as a
power law in the number of matches played. (d) Zipf-Mandelbrot exponent (α) against year. (e) Rank-frequency
distribution against year, normalized by the total number of words in the rule set. Earlier years are blue and more
recent years are red. (f) Percentage of discretion granting words over cumulative matches played [27].


   The number of words is an intuitive measure of the amount of regulation in a rule book—more
words allowing for more regulations to be specified. The first observation in Fig. 2(b) is a power-law
relationship between the rule book size and the number of matches played with an exponent of 0.4—an
instance of sublinear scaling, see Fig. 2(a). Many subsequent figures use cumulative matches as the
independent variable; however match data was only available from 1877, so where the longitudinal
trend of the preceding years (1752-1876) is important, we have kept time (year) as the independent
variable. This indicates that as more matches are played, the number of additional words in the
rule book per match decreases, but never saturates. Additionally, the number of unique words in a
document is often seen as a measure of novelty [28]. In Fig. 2(c) we show that unique words grows as a
power law in the number of matches played (recovering Heaps’ law with a typical exponent of around

                                                                                                            6

0.5).
   From the text statistics alone, we do not obtain a clear indication as to whether cricket rule sets
become more systematized and formalized over time. On one hand, from Fig. 2(e), we notice a great
degree of visual similarity across the 268 years of normalized rank-frequency distributions. This echoes
recent findings of universality in rank-frequency structures of other complex systems [29], driven by
sublinear mechanisms of preferential attachment. This would seem to suggest that the functional form,
and thus the lexical systematicity, of the rule sets remain relatively consistent over time. Figure 2(d)
shows the trend in the exponent parameter α of the Zipf-Mandelbrot fits [19] to the rank-frequency
distributions of words in the rule sets over time (for the individual fits, please see Fig. S4 and S5). Across
the entire corpus of cricket rule sets, the rank-frequency distribution is consistently well-described by a
Zipf-Mandelbrot model, with R2 values exceeding 0.96. On the other hand, in Fig. 2(d) we show that
the Zipf-Mandelbrot exponent fit longitudinally to the rule books is fairly inconsistent, varying between
0.7 to 0.9. This finding hints towards the punctuated and discontinuous nature of the evolution of the
Laws of Cricket, revealed in the next section.
   Even though the text-based measures are able to help us answer many important questions, they
also have limitations. Importantly, there are structural properties to the rule sets that the text-based
measures fail to capture. Cricket rules are organized in a hierarchical tree structure, with different
categories of rules nested in other higher-level categories (see Fig. 3). However, text-based measures
are unable to capture these hierarchical relationships. Additionally, text-based measures are unable
to capture the structural relationships between rules. These structures form the backbone of each rule
set, and are a necessary layer of abstraction for us to understand the evolution of the Laws of Cricket
at a more fundamental level. In our next two sections, we will introduce a structural approach to
analyzing the evolution of rule books, which reveals distinct phases in the Laws of Cricket.


                                   Tree-based measures of evolution

Whilst words in rule books contain the information required to play the game, there is no clear mapping
from the semantics of the rule books to the complexity of the sport as practiced. A principled way
to investigate the increasing complexity of sports rules, that we invoke here, involves extracting the
hierarchies of rules contained within sports rule books, which reveals trees summarizing the structural
complexity of the rules of the game. In a coarse way, one can think of the process of extracting rule
hierarchies as quantifying the qualitative claims proposed by Daston in ref. [1] on how thick or thin
an individual rule is—the thinner and more conditional a rule is, the more nested and deep that rule
is in the rule book. For example, in the 2019 rule book, Law 1.1 on the number of players, which can
by agreement be more or less than 11 players, is less specific and “thicker” than Law 19.2.2.2 on the
placement of flags or posts at the boundaries of the field of play if the boundary is marked out by a
white line.
   Each edition of the Laws of Cricket has a hierarchical structure, with enumerated clauses nested at
multiple levels (see Fig. 3). The placement of clauses within this hierarchy (and thus their relationships
with respect to each other) is not arbitrary—it reflects an intentional choice of the rule makers on how
to organize the semantic content of the rule book. For example, subclauses nested within the same
parent clause typically address comparable issues and function as more specific elaborations of parts
of the broader rule. However, there is no single necessary way to organize a set of rules. Thus,
the structure of the rule set also reflects human judgment and institutional choices in deciding how
to organize the rules. Therefore, studying the evolution of the tree structures gives us insight into
both the underlying relationships between rules, and into how human institutions choose to organize
complex bodies of regulations.
   At a high level, we want to know how these hierarchical structures grow in size. First, we want
to understand the growth in the number of rules in time (i.e., the leaves of the tree). Next, we
want to understand the growth in the number of nodes of the tree: which includes not only the
rules themselves, but also the enumerations that act as organizing elements. In Fig. 4, we show the
correspondence between pages in the rule books and the resultant tree structures for a given year.
These years have been chosen to emphasize key changes in rule book structures.

                                                                                                                       7




FIG. 3: Diagram of rule trees in terms of Laws (the highest-level nodes aside from the root node),
rules (leaves), and structural nodes. Also refer to the corresponding definitions in Box 1. The leaves, which we
refer to as the rules, are determined by individual paragraphs, containing the semantics of the rules (also known as
clauses by rule makers). Each rule is a self-contained semantic packet defined by the rule makers.




   Apart from rule tree size, there are other properties of the tree that we are interested in. The depth
of a tree is one of the measures we use. It refers to the maximum number of edges from the root node
to any leaf in the tree. In our context of the cricket rule sets, an additional layer of depth is introduced
when a clause is divided into multiple subclauses, typically to accommodate more specific elaborations
that would be cumbersome to include within the original clause. Thus, we analyze the depth of the
tree as a measure of the amount of specificity in the rule set.

  We also calculate the average branching factor of the trees. The branching factor of a node refers to
the number of children that it has. For us, the branching factor of a node is the number of subclauses
directly beneath it. We are interested in using the average branching factor of the tree (calculated for
the non-leaf nodes of the tree) to measure the number of distinct elements that rule makers tend to
group within a single category. This quantity may reflect both: (1) the inherent number of meaningful
semantic distinctions within a given topic, and (2) cognitive limits on how many categories humans are
comfortable grouping together before further subdivision becomes preferable. Examining the resulting
branching factor lets us observe how these two forces interact in the organization of the rule set.

   In Figure 5 we show the longitudinal analyses for the evolution of rule trees in the Laws of Cricket.
Figure 5(a) shows a radial representation of a rule tree. By 2019, there are many layers of depth in the
cricket rule set that are all fairly well-developed. Fig. 5(b) displays the trends of both the number of
nodes and leaves with gameplay, and include power law fits to the data (which correspond closely with
the growth of text size). Power-law fits between the number of leaves and nodes versus the number of
matches played were found to have exponents of 0.41 (R2 = 0.890) and 0.45 (R2 = 0.918) respectively.

   Figure 5(c) displays the number of Laws—the number of top-level headers—over time. Given the
exponential growth of the number of rules with time, it is remarkable that the number of Laws does
not follow a monotonically increasing trend. The number of Laws steadily increases until 1857, after
which it jumps to around 55 for around half a century. Thereafter, however, it decreases sharply
from 1939 to 1947, and then again from 1968 to 1980. This indicates that standard models of tree
and network growth, such as Yule processes [30], the Galton-Watson process [31], and preferential
attachment [32, 33], cannot be used to understand the evolution of rule trees in the Laws of Cricket.

                                                                                                                     8


                              Evolution of rule set tree structures
            1774                      1902                      1939                        2019




FIG. 4: Examples of the evolution of the rule trees from close to sport’s inception (1774) to the modern
era (2019). Rule trees are shown side-by-side with samples from the rule books, exhibiting the relationship between
the abstract rule trees and the underlying rule books. See Figures S6 and S7 for all the document trees in the dataset.



    Box 2: Diffusive interpretation of regulatory bloat in the Laws of Cricket

    Assuming that the rate of new rule creation is proportional to the number of new situations encountered
    in the sport [34], we can consider diffusion in a space of situations. A step in this space occurs every
    time a game is played, and the position of a diffusing particle represents the situation of a given game.
    The simplest case of a Brownian process describes a particle traversing an homogeneous M -dimensional
    space [35, 36], which admits r(t) ∼ N (t)1/2 , where r(t) is the typical radius explored by a particle in the
    space of situations. The typical radius explored is a measure of the novelty the system is expected to
    encounter as the process continues. Our empirical exponent (for leaves on trees) of 0.41 is less than 1/2,
    which means that the space of finding new situations in the game of cricket is a sub-diffusive process
    [37]. Sub-diffusive dynamics can be seen through random walks on fractals wherein r(t) ∼ N (t)1/dw ,
    where dw is the walk dimension. Therefore, the emergence of new rules in cricket can be thought of as
    the typical distance traversed on a fractal structure of dimension dw = 1/0.41 = 2.44 [38].
      Under this narrative, the size of the rule book is not affected by the interactions between rules, only
    the number of games to have been played. However, while R(t) increases smoothly with N (t), the
    changes in rule book structures contain discontinuities not visible at this level of the data. This can
    only be explained by considering complexity arising from having unintended interactions between the
    rules. We explore this point further in Box 3.


   Figure 5(d) plots the trend of average branching factor with gameplay. Figure 5(e) and (f) show
the trends of average depth and maximum depth of the tree with gameplay respectively. The average
branching factor starts at approximately 15, and climbs up to 30 in the year 1932. However, the
branching factor plummets to 5 in the year 1939, and has remained around that level ever since. This
is an indication that the average number of subclauses in a clause decreases significantly from 1932-

                                                                                                                          9


                 (a)                               (b)                          (c)
                                                                                                            1939
                                                                                              1884




                                                                                                     1947          1968
                                                                                        1857




                                                                                                                   1980




                 (d)                              (e)                           (f)
                           1932                                          2000         1939




                                                          1939    1968




                            1939

                                                           1932                        1932




FIG. 5: Analyses of rule set tree structures. (a) Radial visualization of the tree structure of the 2019 rule set,
colored by node depth, using the twopi network layout. (b) Count of nodes and leaves over cumulative matches played;
R2 for number of nodes is 0.918 while R2 for number of leaves is 0.890. (c) Number of Laws over year. (d) Average
branching factor over cumulative matches played. (e) Average depth over cumulative matches played. (f) Maximum
depth over cumulative matches played.



1939. This could be reflective of a decision of the rule makers to group subclauses in smaller groups.
Even as the trees grow deeper from the year 1939 onward, the mean group size stays the same.
  Turning our attention to tree depth, we find that the maximum depth of the rule set increases from
2 to 6 between the years 1932 and 1939. This means that by 1939, there is at least one section of the
rule set that differentiates to 6 layers deep. The maximum depth then stagnates at the range of 5-6
thereafter. At face value, this might seem to suggest that after the significance increase in specificity
and complexity of the cricket rules from 1932 to 1939, neither of them increased significantly thereafter.
We notice a different trend for the graph of average depth. Indeed, average depth does shoot up from
1932 to 1939, it only increases from 2.0 to 2.9, which reflects that a majority of branches in the cricket
rules did not reach the maximum depth of 6. We then see the average depth of cricket rules increase
in two bounds, all the way to 3.8 by the year 2000. This seems to suggest that the specificity and
complexity of cricket rules continued to increase even after 1939. Indeed, when we inspect the radial
tree visualizations over time (see Fig. 4), we notice that most of the outer concentric circles in 1939
are sparsely populated, but get slowly filled in with successive years of cricket rule sets. Thus, we see
specificity and complexity going from being an artifact of a single part of the cricket rules to being the
norm across the cricket rules.


                                   Interdependency-network measure of evolution

We now turn our attention to another important aspects of the Laws of Cricket—citations. Beyond
acting as a means for organization, citations provide insight into patterns of interdependency and
endogenous rule change that naturally arise within the game and its rules. Rules connected through

                                                                                                                  10

citations are more likely to interact or govern related aspects of the game, and are thus more likely to
drive changes in one another. Rule changes affect gameplay, and these changes in gameplay in turn
prompt adjustments to the rules [6]. Interdependency networks thus become a data-rich proxy for us
to quantify the strength of these relations.

   Box 3: Interacting rules—phase transitions in the Laws of Cricket

   While the growth of rule book size is well dictated by the number of matches played, the evolution of
   structure in the rule book is not smooth. As shown in Fig. 5(d), and throughout the evolution in Fig. 4,
   the rule hierarchies evolve with punctuated events delineating periods of smooth structural change.
   Prior to the phase transition in the average branching factor in 1939, the smooth change constituted a
   gradually growing branching factor. After the phase transition in 1939, the branching factor remains
   constant at around a value of ∼ 5. This discontinuous restructuring in the Laws of Cricket resembles
   a first-order dynamical phase transition [39, 40]—defined by the presence of discontinuities in an order
   parameter as a system evolves in time, which in our case is the branching factor of the rule tree.
   Additionally, prior to 1835, the Laws of Cricket did not contain citations between the Laws, whereas
   in the most recent datasets the Laws prolifically cite each other.
      A side effect of decreasing the branching factor and increasing the depth of the rule trees is that rules
   become increasingly more specific. Newly evolved rules are more easily codified in these frameworks.
   In addition, existing rules are less likely to have unintended interactions with other rules due to more
   efficient codification. Concurrently, while rule trees become significantly deeper in time, and in a
   colloquial sense more modular, the interdependency networks become less modular in time, shown
   in Fig. 8(e)-(f). This signifies different functions for the organization of the rule books through rule
   trees, and the interdependency of the rules themselves. While the interdependency networks show
   that the Laws of Cricket become more dependent on each other in time, with both lesser modularity
   and greater clustering, this interdependence is semantically separated by restructuring of the rules into
   more meaningful categories. Overall, this allows the game to become increasingly interconnected, while
   the rules maintain their legibility to laypeople.




               Interdependency networks become increasingly complex in the Laws of Cricket

We aggregate all citations at the level of Laws, from which we construct weighted, directed interdepen-
dency networks of each year’s rule set. Due to earlier rule sets either lacking rule numbers or lacking
regular expressions that are indicative of citations, we are only able to construct interdependency
networks starting from 1835. Basic summary statistics for these networks can be found in Fig. S1.
First, we want to estimate which functional forms best represent the in-weight and out-weight dis-
tributions of the interdependency network; this will allow us to construct model mechanisms on how
these networks evolve. Past research has used in-degree distributions, out-degree distributions, and
clustering coefficients to classify networks into networks of different types, e.g., scale-free networks,
random graphs, and hierarchical networks [41], and to construct narratives about regulatory evolution
in gene-regulatory networks.
   The first row in Fig. 6 illustrates three interdependency networks. The second and third rows
in Fig. 6 contain the in-weight and out-weight distributions of the interdependency networks. The
in-weight and out-weight of a node correspond to the total weight of incoming and outgoing edges
respectively. Erdős–Rényi random graphs typically exhibit approximately Poisson degree distributions,
whereas networks generated by preferential attachment mechanisms tend to exhibit power-law (scale-
free) degree distributions. In practice, however, preferential-attachment networks are finite, and finite-
size effects often cause their degree distributions to be better approximated by a power law with an
exponential cutoff [42, 43]. Thus, we fit Poisson, power-law distributions, and power-law distributions
with exponential cutoffs to the empirically observed weight distributions for each year. Since the
graph is directed, we look at both in-weight and out-weight distributions to see if they exhibit different
behavior; using the Akaike information criterion (AIC) [44] to identify the model that best fits the
data.
   Figure 7 displays the best model fits to the in-weight and out-weight data across the duration of the

                                                                                                                                                                                                                                                                              11

                                   1918                                                                                  1962                                                                                    2019
                                                                                                                                                                                                 36


                                                                                                                                             5

                                                                                                                                                                                                                                                7
                                                                                                                                                                                                                                          10
                                                                                                                                        8
                                                                                                                                   31                                                       15
                                                                                                                                                                                                            1
                                             35                                                                                                                                                                            9         6
                                                                                                                                                                                                      40

                                                                                                                                                 6
                                                                                                      35
                 54 55
                              24
                                                                                                                                                                                                                                                5
                                             34                                                                                                                                                             13                 8
                         53                                                                                              25
                               1        41         50                                                          20

                                                                                                                         44 21
                                                                                                                                        4

                                   44   2
                                                              47
                                                                                                                                        30
                                                                                                                                                                                            14
                                                                                                                                                                                                                      16
                                                                                                                                                                                                                           11             2              4


                                                                                                               18
                                                                                                                              19
                                                                                                                                                                                                                 12
                                            45                          20
                                                                             19                       38            47


                                                                                                                                                                                                                                     42
                                                  13
                                                            28                                  42    29                                                           22
                                                                                                                                                                                                       29                                       19
                                                                                                                                                                                                                                                         3

                                                                                                                                                                                                                                    24
                                                                                                                                                          1


                                                        16 26
                                                                                                                                                                             13
                                                              42                                                                                                                  14   16




                                                        23
                                                                                                41                            46                 12
                                                                                                                                                                                                            17
                                                                                                                                                                                                                                          31

                                                           30
                                                                                                                                                                        17

                                                   25
                                                                    29                      2

                                                                                                     40             27                                        10                                                 20 41         26
                                                                                                                                            26                                                         35
                                                                   27
                                                                                                          43
                                                                                                                                                     45


                                                                                                36    37                                                                                                              21                 18
                                                                                                                                                                                                                                                         25    38
                                                             32
                                                                                                                                                                                                                           28 27
                                                                                                                                                                                                                                                                    32

                                                               22                      39
                                                                                                                                                                                                                                                    33
                                                                                                                                                                                                                                                              39
                                                                                                                                                                                                                  22
                                                                                                                                                                                                                                                                         30
                                                                                  34


                                                                                                                                                                                                                           23                  37
                                                                                                                                                                                                                                    34




FIG. 6: Evolution of the interdependency networks from 1918 to 2019. Row 1: interdependency network
visualizations in Gephi for the years 1918, 1962, and 2019. Row 2: in-weight distributions for those years, with best fit
distributions plotted over the empirical data. In the legend, the distribution labeled with a ⋆ indicates the maximum
likelihood distribution chosen from model selection. The legend also indicates the best fit parameter values, whose
distributions functional forms are specified in the Materials and Methods. Row 3: out-weight distributions for those
years.



rule sets. Overall, the power-law distribution is the best fit for the interdependency networks, for both
in-weight and out-weight. However, two notable deviations emerge. First, for in-weight and out-weight,
the power law with exponential cutoff outperforms the other two models for a few years in the last
two decades of the rule set, even after the penalization from the AIC for having an extra parameter.
Secondly, there are periods where in-weight (but not the out-weight) is best modeled by a Poissonian
distribution; this indicates a difference during these periods in how edge tails (going out of citing Laws)
and edge heads (going into cited Laws) are distributed among the Laws of Cricket. Nevertheless, the
majority of the distributions are still best approximated by either a power-law distribution or a power-
law distribution with an exponential cutoff. This is consistent with the family of scale-free networks,
which commonly arise via the process of preferential attachment, whereby highly connected nodes have
an increased probability of acquiring additional links.
   Having used the in-weight and out-weight distributions of individual interdependency networks to
characterize the evolution of the interdependency network over time, we now turn to trends in classic
network-level summary statistics to obtain a fuller picture of the evolution of law interdependence in
cricket. In Fig. 8 we present six plots of summary metrics as functions of time. First, in Fig. 8(a),
we observe that the average weight of all dyads in the network increases steadily over the period

                                                                                                                      12




FIG. 7: Timeline indicating the best model fit for in-weight and out-weight over the duration of the
rule set.


                 (a)                            (b)                            (c)




                 (d)                            (e)                            (f)




FIG. 8: Summary figure of interdependency networks statistics. (a) Average edge weight, including dyads
with zero-weight. (b) Gini coefficient of in-strength and out-strength of the Laws over time. (c) Plot of the reciprocity
of the weighted graph relative to a random baseline, ρN M , over time. (d) Various measures of clustering coefficient
over time, aggregated at the network level. (e) Modularity over time. (f) Number of communities over time.



leading up to 2000, after which it rises more sharply. This reflects the growing importance of rule
interdependence over time. Second, in Figs. 8(b), we show that the Gini coefficients of the in-strengths
of nodes systematically decrease over time, indicating that rule importance becomes more evenly
distributed as the rule set evolves. A similar trend is also observed for out-strengths (not shown).
Third, in Fig. 8(c), we examine how the reciprocity, ρN M , of the interdependency network—a measure
of “does the node I cite cite me? ” introduced in ref. [45]—changes over time. We observe an overall
increasing trend in ρN M , indicating that the interdependency network becomes more reciprocal over
time. Notably, these measures of reciprocity are already normalized with respect to a random baseline
with the same number of nodes and weighted edges. Thus, the observed increases are not simply
a consequence of changes in network size or density, but instead reflect a genuine rise in reciprocal
interactions between Laws.
   Zooming out from the dyad level, we next use clustering coefficients to investigate closure at the
local level. In Fig. 8(d), we examine how these coefficients evolve over time. We observe an increase in
all measures of the clustering coefficient from 1932 to 1939, followed by a much steeper rise from 1992

                                                                                                       13

to 2000. The weighted average local clustering coefficient exhibits less pronounced variation compared
to the other two measures. As with the reciprocity observed at the dyadic level, we again find an
overall increase in clustering over time. Taken together, these results indicate that the closure of the
interdependency networks is increasing over time.
   At the network level, we quantify the separability of the network using modularity. Unlike clustering,
modularity is not restricted to immediate neighbors—communities may include Laws that are not
directly connected. We apply the Clauset–Newman–Moore greedy modularity maximization algorithm
to identify communities in the network [46]. In Fig. 8(e), we observe an overall decreasing trend in
modularity over time, and in Fig. 8(f) we observe that the number of communities detected by the
algorithm decreases over time. Notably, this happens even during the period when the number of Laws
is increasing, indicating that newly added Laws are increasingly absorbed into existing communities
rather than forming new ones. In sum, this means that even as Laws are being agglomerated into
communities, we still see an increase in the links between these communities.
   These findings present an apparent paradox: network closure increases over the duration of the rule
set—as evidenced by rising reciprocity and clustering coefficients—while modularity simultaneously
declines. However, the two trends are not contradictory, but complementary. Greater closure produces
tighter local cycles and reinforcing loops that can drive endogenous rule change within clusters of
closely related rules. Declining modularity, meanwhile, signals a proliferation of bridging edges that
span community boundaries, ensuring that such change does not remain locally contained. Together,
these structural properties create the conditions for rule change to both self-reinforce within clusters
and propagate outward across the broader network.




                      Interdependency networks reveal changes in the cricket zeitgeist


We now look at the importance of individual Laws using eigenvector centrality to quantify how the
importance and interconnectedness of individual Laws evolves over time. For us, a Law’s eigenvector
centrality is determined by the importance of the Laws that cite it and how frequently they do so.
By examining how the ranking of a Law based on its eigenvector centrality changes over time, we can
make semantic claims about changes to its prominence as well.
   We calculate the eigenvector centrality distribution across nodes for each year of the Laws of Cricket,
and then find the top five nodes per year. As in our case, previous research has conducted eigenvector
centrality on weighted, directed networks [47–49]. For each year, we hand-label the top five Laws
by comparing the Law number of the node back to its text label in the rule set PDF. For the sake
of interpretability, we aggregate these Laws into four general categories: (1) batter dismissals, (2)
umpires, unfair play and conduct, (3) fielders, and (4) miscellaneous. These categories were determined
by inspecting the Laws that appeared in the top five rankings. We visualize the evolution of the top
five categories of rules in Fig. 9.
   Over the course of evolution of the Laws of Cricket, we see a very clear shift in the importance
of different classes of Laws. Prior to the middle of the 20th century, batter dismissals dominate the
top-five Laws. However, from the latter half of the 20th century through to the present day, this
shifts towards the Laws that govern umpires, unfair play and conduct, as well as those that govern
the fielder. The shifting importance in the themes of individual Laws could be explained simply by
the types of Laws that become difficult to interpret in different eras of the game. Early in the history
of the Laws, core aspects of gameplay (e.g., batting) generated most interactions with other Laws. In
the modern era, by contrast, interactions are increasingly driven by more nuanced aspects of the game
(e.g., fair and unfair play). However, this could also be indicative of a shift in the relative importance
of the various Laws of Cricket, and the increasing importance of regulating the regulators—a sentiment
shared by Juvenal two millennia prior: “but who will watch the watchmen?” [50].

                                                                                                                     14




FIG. 9: Timeline of categories of laws in the top five, ranked by eigenvector centrality. We see a
systematic shift in importance of the laws, with earlier eras deeming Laws related to gameplay the most important,
and more recent years deeming Laws related to officiating the game as more important.



                                                 DISCUSSION


In this study, we have uncovered several core principles of regulatory evolution from the Laws of
Cricket centered around the growth of rule book size, phase transitions in the rule set structures, and
increased interdependence between rules. Importantly, these changes point to more general principles
to be explored in regulatory systems writ large—principles that we illuminate in this discussion.
   First, we showed over nearly three centuries that the Laws of Cricket grow exponentially in time and
as a sub-linear power law in the number of matches played. This indicates that rule change happens
primarily when people witness novel situations occurring in the game that are not anticipated by
existing rules. Rule makers deliberate over these situations, and their deliberations sometimes lead to
rule change. This appears to be a generic mechanism underlying regulatory evolution across diverse
systems, including bureaucracies and genetic regulation. In the latter case there is, of course, no rule
maker; instead, natural selection selects for useful regulatory mutations from large populations of cells.
For cricket, as more matches are played the rate of discovery of novel situations decreases with time—
an empirical law not observed for other rule systems such as the US Code which grows as N 3 with
population size (see ref. [17]) or the number of regulatory genes in prokaryotes and eukaryotes which
grows as N 1.9 and N 1.3 with genome size respectively (see ref. [14, Fig. 1]). This indicates that while
the mechanism of generating new rules based on encountered novelties may be universal, the details
dictating how fast rules grow are highly system specific.
   Second, we observe a phase transition in the organization of the Laws of Cricket. Prior to 1939,
the branching factor of the rule trees increased rapidly, after which it stabilized around a value of
(around) five. This increase in rule depth (and subsequently rule specificity) resembles other systems
of regulation, and provides some context to qualitative claims made by Daston in ref. [1] regarding the
thickness of rules. For example, the prokaryotic-to-eukaryotic transition in biology was accompanied
by a qualitatively observed increase in regulatory depth: more enhancers across the genome leading to
more factors that can activate or suppress individual genes; chromatin actively restricts the accessibility
of regions of the genome; insulator proteins (e.g., CTCFs) isolate regions of the genome preventing
interactions outside that region. In short, regulation in eukaryotes is much more specific than in
prokaryotes, similar to what we see in the evolution of the Laws of Cricket. With reference to Daston,

                                                                                                     15

our quantitative analyses show that not only do thick (broad) and thin (specific) rules exist within
the same rule set, but that in general there is a trend for thick rules to be replaced by a multitude of
thin rules. Broad rules are repeatedly confronted by exceptions, which become codified as an increased
number of fine-grained and specific rules. In general, our analyses provide evidence that increasingly
conditional and thinner rules are the natural consequence of the regulatory evolutionary process.
   Third, we found that citations in the rule books paint a complex picture of how interdependencies
form as rule books evolve. While later rule books have highly clustered interdependency networks, the
modularity of those networks also decreases. This indicates that as the Laws evolve they become in-
creasingly interconnected and themes in the Laws are harder to disentangle. We observe similarities to
gene-regulatory networks in that the in-weight and out-weight distributions between Laws are generally
power-law [41], suggestive of preferential-attachment-like mechanisms being responsible for the emer-
gence of regulatory structure in both cases. Importantly, the interdependency networks also allowed
us to see the changing importance of themes in the rule book. Early on, rule books were dominated
by rules related to aspects of gameplay, but later it is found that the most vital rules center around
the regulation of the game itself—Laws related to officiating and unfair conduct. This finding, in the
context of governmental bureaucracies, makes sense—interactions between rules and non-trivialities in
their implementation lead to the proliferation of “rules about rules”. In sum, cross-system comparisons
suggest a common pattern of increasing regulatory interdependence, greater clustering, and shifting
functional priorities as regulatory systems evolve.
   Regulatory systems evolve from simple lists of broadly interpretable rules into increasingly condi-
tional, interconnected, and deeply structured regulatory architectures. There is fertile ground for our
analyses to be replicated and extended to other longitudinal rule sets, across many other domains
in the social and biological sciences. Our study provides a baseline dataset and set of analyses that
can be extended across other rule domains, hopefully providing further evidence for the principles of
regulatory evolution.


                                  MATERIALS AND METHODS

                                   The Laws of Cricket Data Set

We collected all forty-four editions of the Laws of Cricket, spanning 1752-2019 (268 years), from the
library at the Marylebone Cricket Club at Lord’s Cricket Ground in London. All rule books that were
available from the archives were scanned with a CZUR ET18 Pro Professional Document Scanner,
with built-in auto-flattening software. These editions were scanned at the premises (over a three
day period in September 2024), where optical-character recognition (OCR) software was then used
to convert the scanned documents into machine-readable text. We cleaned this text with Google’s
Gemini AI. From the AI-cleaned texts, we then extracted the word statistics, hierarchical relationships
between the rules (tree structures), and interdependencies between the rules as measured by the
interdependency networks between Laws in the rule books. A summary of this process from data
collection to construction of the processed data is given in Fig. 10. For more details, please refer to
the Materials and Methods. For access to the data in raw, text-corrected, and processed forms, please
see the Data Availability Statement below at the end of the text.


                            Processing of the Raw Cricket Rule Books

Having all the scanned PDF files of the raw cricket rule books, the first step was to decide which
version of the yearbook to keep when multiple versions existed for the same year. There were different
publications that we found—some containing rules for a single year, some containing rules for multiple
years—and we had to determine which version to use as the data point for that year in our analysis.
We thus developed heuristics to make this determination, such as whether the rule set was a primary
source (as opposed to part of a compilation), as well as whether its contents and structure made sense
chronologically given the rule sets that came before and after it.

                                                                                                                        16




FIG. 10: Flow chart depicting the steps in the data pipeline. We cleaned the raw text data and derived two
alternate representations of the cleaned text data: (i) the rule set structure trees/networks, and (ii) the interdependency
networks. Finally, we visualized the trends for various metrics of these different representations of the cricket rule set.




   The next step was to decide which sections of the rule set to keep for our analysis. Over these
centuries, these rule sets often included some additional segments: ranging from segments on the
dimensions of the balls or wickets, to segments on Laws for specific countries, to segments on rules of
county cricket that centered more on how players can qualify for certain competitions. We developed
heuristics to determine which segments to keep, such as prioritizing rules related to gameplay, as well
as factoring in whether the rules were in the main enumerated rule set or in additional segments at the
end. See the Data Appendix (data_appendix.xlsx) in the GitHub repository for a detailed description
of the aforementioned heuristics.
  After finalizing the rule set version for each year and the contents to keep for each of them, we did
a manual check of the PDF files to check for strange anomalies (e.g., missing pages, pages wrongly
ordered, errors in the Optical Character Recognition output). In most cases, this just involved deleting
unnecessary segments; in rare instances where there was missing content, we had to look at the trends of
the corresponding segments in the preceding and following rule sets to interpolate the missing content
contained, and imputed it into the text file.
  The final step was to use the Gemini API to do the remaining cleaning, with the following prompt:
“Please correct the following OCR-extracted text by fixing typos, spacing, and punctuation. Ensure
that the cleaned text remains true to the original meaning without adding or removing content. Return
only the cleaned text without additional comments. Original text: text”.
This gave us machine-readable .txt files with the text for each of the years with cricket rule sets,
that we would carry on to use for constructing the rule book trees and interdependency networks. A
summary of this processing procedure is provided in Fig. 10.

                                                                                                       17

                         Fitting Zipfian Distributions to the Rule Set Data


We first used the nltk Python package to clean and tokenize the text of each rule set. Next, we
obtained the normalized rank-frequency distribution of the words in each rule set, using the relative
frequencies of words rather than raw counts. We then fit a Zipf-Mandelbrot curve f (r) ∝ (r + β)−α to
this rank-frequency distribution [51], and obtained the parameters α and β along with R2 goodness-
of-fit. We plot the exponent α over time in Fig. 2(d), and we show all Zipf-Mandelbrot fits in Figs. S4
and S5.




                     Making the Rule Book Trees from Document Structure


Different years of the rule books had different numbering schemes to codify their document structure.
For example, the 1980 rule set was enumerated via a combination of numbers, letters and roman
numerals to indicate different levels of depth in the rule set (e.g. “8(a)(i)”), while the 2019 rule set
was enumerated via a decimal system (e.g. “19.1.1.7”). In order to extract their rule set structure
trees, we needed algorithms that used regular expression matching to identify the aforementioned
expressions signifying enumeration. However, these differences in numbering schemes meant that
different algorithms were required for each.
   Fortunately, rule books from the same time period often shared a numbering scheme. We wrote
different algorithms for different time periods of rule books grouped by the numbering schemes they
used, and automatedly extracted the rule set structure for the whole dataset. This structure was saved
in the .yaml file format, a data format that allows for easy storage of hierarchical data.
   After that, we used the anytree Python package to convert the .yaml file data into a .html visu-
alization of the tree structure. As a correctness check, for each of the .html visualizations, we did a
comparison with the original PDF of the rule set to check if there were discrepancies. For examples,
please see Fig. 4. This was first used to identify and rectify issues with the algorithms used to ex-
tract the rule set structures from the rule set text files. Often, however, there were minor errors in
the cleaned text files themselves (generated by Optical Character Recognition and processed through
Gemini) that distorted the expressions used to identify enumeration and made the algorithm unable to
detect them. In these instances, we rectified the issues in the text files themselves before re-generating
the tree.
   Although visualizing the rule set structures as trees was intuitive, one limitation was that the trees
were extremely long horizontally, and hence it only the tree visualization was only helpful when zooming
in on a particular segment of the tree. In other words, it was difficult to gain any insight from looking
at the tree as a whole. To address this, we generated a network visualization of each tree in a radial
structure: generating visualizations separately with the kamada-kawai layout and the twopi layout
from NetworkX.
   Lastly, one degree of freedom we introduced was a distinction between “original” and “flattened” rule
set structure trees. We were not interested in merely how deep the tree is purely in terms of syntax:
instead, we wanted to use the syntactic depth of the tree as a proxy for the degree of specificity of
rules. In our original tree configuration, enumerating the paragraphs with numbers added an extra
layer of depth to the tree, causing a jump in average depth at around 1828. However, merely tacking a
number onto each paragraph was extremely unlikely to correspond to an increase in specificity of the
rules. Hence, we decided to create a “flattened” version of the rule set, that places rule paragraphs on
the same level of depth of the tree as the enumerations they correspond to, rather than having an extra
level of depth for the paragraphs. This would ensure that our measure of the tree depth syntax-wise
would actually correspond to the quantity we were interested in measuring, the degree of specificity of
the rules.

                                                                                                       18

                               Making the Interdependency Networks

Again, different years of the Laws of Cricket recorded citations in different ways. Initial attempts to
use Generative AI to detect citations were unsuccessful, hence we resorted to using regular expression
matching.
  First, we adapted the code from parsing the document structures, and used it to match every rule
in the rule set with the rule text that it contained. Next, we used regular expression matching to
identify citations in each block of rule text, recording both the citing rule and the rule being cited.
We then aggregated these citations at the Law level, recording the total citations from rules in one
law to rules in another law. After that, we constructed a directed, weighted graph in NetworkX where
the nodes represented the Laws, and the weights of the directed edges were the total citations from
the Law represented by the source node to the Law represented by the target node. Lastly, we used
network visualization software Gephi to visualize the network, determining the size and color of the
nodes based on their degree, for examples please see Fig. 6(top row).


                            Model-Fitting to In- and Out-Weight Distributions

After generating and visualizing the interdependency networks, we moved on to our analysis of the
networks. We obtained the in-degree, out-degree, in-weight and out-weight distributions for each
year’s interdependency network. Then, we fit Poisson, power-law, and power-law with exponential
cutoff distributions to the observed data, which have the respective functional forms:

                                           P1 (x) = λx e−λ /x!,                                       (1)
                                                        −α
                                           P2 (x) ∼ x        ,                                        (2)
                                                     −λx −α
                                           P3 (x) ∼ e            x   ,                                (3)

where the latter two distributions are specified up to their normalization constants. We used the
Akaike-information criterion (AIC) to choose the best fit between the proposed functional form and
the data. This ensures that the two-parameter power-law distribution with exponential cutoff does
not get an unfair advantage over the single-parameter power-law and Poisson distributions.
  It is worth noting that we fit all our models on strictly positive support values—nodes with de-
gree/weight equal to 0 were excluded from consideration. The reason for this was twofold: (1) power-
law distributions are undefined at x = 0, which makes it impossible to include nodes with degree/weight
equal to 0 in the fitting process, and (2) we can reasonably consider nodes with 0 degree or weight to
not be a part of the interdependency network, since they are neither cited nor contain citations. For
consistency, we wanted to make sure all distributions were fit on the same support, hence these nodes
were removed for all three distributional fits. Additionally, we normalized distributional fits over their
observed support, rather than their full theoretical domain (i.e., the positive integers). This ensures
that all three distributions were evaluated as conditional distributions over the same support, making
their AIC scores directly comparable.


                                          Eigenvector Centrality

For the eigenvector centrality, we computed eigenvector centrality both with and without edge weights
factored in. The rankings of the Laws (top-five and individual case studies) were constructed based
on eigenvector centrality with edge weight factored in. There were a couple of complications for the
labeling of Laws with their eigenvector centrality. The first was that the Law number of a Law changes
over time. For example, the Law “Caught” is Law 22 in 1896, Law 35 in 1947, Law 32 in 1980 and
Law 33 in 2019. Additionally, not all Laws were stable over time. For example, over the lifespan of the
Laws of Cricket, “The Fieldsman” was renamed to “The Fielder”, “Handled the ball” was subsumed into
“Obstructing the field”, “Appointment of Umpires” was subsumed into “The Umpires”. These factors

                                                                                                                 19

combined meant that there was no clean automated way to track where a single Law was in the rule
sets over time. Hence, all labeling had to be done manually, by looking through the rule set PDFs and
identifying the rule of interest.
   We constructed the table of the top five ranked Laws over time. For each year, we took the eigen-
vector centrality of the nodes in the interdependency network and ranked them in decreasing order.
We then took the Law numbers of the top five Laws and searched them up in the rule set PDFs to
identify the name of each Law. We did this for all years of the rule sets that we had citation data for.
While each of the Laws in later years had a clear title, there were instances in earlier rule sets where
either (1) the title would contain multiple Laws, or (2) the Law had no title at all. This made it hard
to assign a precise label to the Law—however this was still enough for us to classify the Law into one
of the four categories that we developed.



                               Some Concrete Examples of Eigenvector Centrality


For concreteness, in Figure 11 we chose three specific Laws as case studies and tracked their rankings
over time. Each Law exemplifies the aforementioned trends in the Law category that it belongs to.
The Law “Caught” regulates the most common method of batter dismissal, where the ball is caught
after being hit before it touches the ground. While it experiences a period of brief popularity from 1900
to 1923, we see a marked and steady decline in its ranking from 1923 onward. The Law “Fair/Unfair
Play” contains rules outlining conventions of the game that protect the “Spirit of Cricket”. While this
Spirit of Cricket lacks a precise definition, it is explained in the Preamble to the Laws of Cricket [52],
and contains provisions on issues such as ball tampering and distracting the opposition. The Law
was only introduced in the later years of the Laws of Cricket, from 1939 onwards—but ever since its
introduction, was consistently one of the highest-ranked Laws. The Law “The Fieldsman” contains
rules regarding the fieldsmen, who are the players that try to collect the ball after it is struck by the
striking batter, so as to limit the number of runs scored by the striker or to get a batter out. This
Law ranked fairly highly in the beginning (6th-8th), before dipping in importance from 1902 to 1947.
However, it regained ranking thereafter, eventually becoming the most important Law in the game.




FIG. 11: Ranking of “Caught”, “Fair/Unfair Play” and “The Fieldsman” over time. Respectively, these
show examples of: Laws that start out prominent but become less relevant in recent times; laws that remain important
since their introduction; and laws that fluctuate in their importance over time.

                                                                                                         20

                                       ACKNOWLEDGMENTS

JH would like to thank the Marylebone Cricket Club, in particular Alan Rees, for their hospitality
and expertise in the cricket rule books whilst JH conducted the data collection. JH would also like
to thank Marina Dubova and Tom McCarthy for their curiosity, ideas, and motivation. DC would
like to thank the Santa Fe Institute education programs, funded by the Darla Moore Foundation and
the McKinnon Family Foundation. DC and JH would like to thank Jeremy Van Cleve, Simon DeDeo,
and Harrison Hartle for useful discussions. The authors would like to acknowledge the support of
the National Science Foundation Grant Award Number EF–2133863. HY acknowledges the NRF
Global Humanities and Social Sciences Convergence Research Program (2024S1A5C3A02042671) and
the support from the Institute of Management Research at Seoul National University.


                                    AUTHOR CONTRIBUTIONS

Conceptualization: JH, with input from all authors. Preliminary computational analysis: JH. Exten-
sive computational analysis: DC. Data acquisition: JH. Data processing: JH and DJ. Supervision:
JH, with input from GBW and HY. Consultation on data processing pipeline: DJ. Funding acqui-
sition: HY, GBW and CK. Figures: DC. Contributed computational analytic tools: JH and DC.
Writing–original draft: JH and DC. Writing–review and editing: all authors.


                               DATA AVAILABILITY STATEMENT

The data, figures, and code used to generate the data and figures are all available at GitHub:
https://github.com/ZaniuSchiaaa/cricket-rule-evolution.




 [1] Lorraine Daston. Rules: A Short History of What We Live By. The Lawrence Stone Lectures. Princeton
     University Press, Princeton, NJ, 2022.
 [2] M Madan Babu, Nicholas M Luscombe, L Aravind, Mark Gerstein, and Sarah A Teichmann. Structure and
     evolution of transcriptional regulatory networks. Current Opinion in Structural Biology, 14(3):283–291,
     2004.
 [3] Darrin T Schultz and Oleg Simakov. Topological approaches in animal comparative genomics. Annual
     Review of Animal Biosciences, 14(1):17–48, 2026.
 [4] Reinhart Heinrich and Stefan Schuster. The regulation of cellular systems. Springer Science & Business
     Media, 2012.
 [5] Daniel Martin Katz, Corinna Coupette, Janis Beckedorf, and Dirk Hartung. Complex societies and the
     growth of the law. Scientific Reports, 10(1):18737, 2020.
 [6] James G. March, Martin Schulz, and Xueguang Zhou. The Dynamics of Rules. Stanford University Press,
     Stanford, CA, 2000.
 [7] Eric H Davidson. Emerging properties of animal gene regulatory networks. Nature, 468(7326):911–920,
     2010.
 [8] Douglas H Erwin and Eric H Davidson. The evolution of hierarchical gene regulatory networks. Nature
     Reviews Genetics, 10(2):141–148, 2009.
 [9] Alberto Medina, Mark Allman, and Sally Floyd. Measuring the evolution of transport protocols in the
     internet. ACM SIGCOMM Computer Communication Review, 35(2):37–52, 2005.
[10] Wray Vamplew. Playing with the rules: Influences on the development of regulation in sport. The
     International Journal of the History of Sport, 24(7):843–871, 2007.
[11] Anke Hassel. The evolution of a global labor governance regime. Governance, 21(2):231–251, 2008.
[12] Corinna Coupette, Janis Beckedorf, Dirk Hartung, Michael Bommarito, and Daniel Martin Katz. Mea-
     suring law over time: a network analytical framework with an application to statutes and regulations in
     the United States and Germany. Frontiers in Physics, 9:658463, 2021.

                                                                                                                 21

[13] Michael J Bommarito II and Daniel Martin Katz. Measuring and modeling the US regulatory ecosystem.
     Journal of Statistical Physics, 168(5):1125–1135, 2017.
[14] Erik van Nimwegen. Scaling laws in the functional content of genomes. Trends in genetics, 19(9):479–484,
     2003.
[15] Vicky Chuqiao Yang, Christopher P Kempes, S Redner, Geoffrey B West, and Hyejin Youn. Regulatory
     functions from cells to society. arXiv preprint arXiv:2409.02884, 2024.
[16] Vicky Chuqiao Yang and Levi Grenier. What Leads to Administrative Bloat? A Dynamic Model of
     Administrative Cost and Waste. Proceedings of the National Academy of Sciences, 2026. (In Press).
[17] Dawoon Jeong, James Holehouse, Jisung Yoon, Christopher P Kempes, Geoffrey B West, and Hyejin
     Youn. A Dataset Showing a Century of Evolution in the Complexity of the United States Legal Code.
     Scientific Data, 2026.
[18] George Kingsley Zipf. The Psycho-Biology of Language: an Introduction to Dynamic Philology. Houghton
     Mifflin, Oxford, England, 1935.
[19] Benoit B. Mandelbrot. An Informational Theory of the Statistical Structure of Languages. In W. Jackson,
     editor, Communication Theory, pages 486–502. Academic Press, Princeton, 1953.
[20] V. Balasubrahmanyan and S. Naranan. Quantitative linguistics and complex system studies. Journal of
     Quantitative Linguistics, 3:177–228, 12 1996.
[21] R Ferrer i Cancho. The variation of Zipf’s law in human language. Eur. Phys. J. B, 44(2):249–257, March
     2005.
[22] Christian Bentz, Douwe Kiela, Feli Hill, and Paula Buttery. Zipf’s law and the grammar of languages: A
     quantitative study of Old and Modern English parallel texts. Corpus Ling. Ling.. Theory, 10(2), January
     2014.
[23] Nicolas Bérubé, Maxime Sainte-Marie, Philippe Mongeon, and Vincent Larivière. Words by the tail:
     Assessing lexical diversity in scholarly titles using frequency-rank distribution tail fits. PLoS One, 13(7):1–
     31, 07 2018.
[24] Max Weber. Economy and society: A new translation. Harvard University Press, 2019.
[25] Peter J. Richerson, Jenna Bednar, Thomas E. Currie, Sergey Gavrilets, and John Joseph Wallis, editors.
     Institutional Dynamics and Organizational Complexity: How Social Rules Have Shaped the Evolution of
     Human Societies Throughout Human History. Cultural Evolution Society, 2023. Open Access Book.
[26] ESPNcricinfo. Espncricinfo statsguru: Cricket statistics database. https://stats.espncricinfo.com/
     ci/engine/stats/index.html, 2026. Accessed: 2026-03-09.
[27] Georg Henrik von Wright, editor. An Essay in Deontic Logic and the General Theory of Action: With a
     Bibliography of Deontic and Imperative Logic. North-Holland Pub. Co., Amsterdam, 1968.
[28] Vittorio Loreto, Vito DP Servedio, Steven H Strogatz, and Francesca Tria. Dynamics on expanding spaces:
     modeling the emergence of novelties. Creativity and Universality in Language, pages 59–83, 2016.
[29] James Holehouse, S Redner, Vicky Chuqiao Yang, PL Krapivsky, Jose Ignacio Arroyo, Geoffrey B West,
     Chris Kempes, and Hyejin Youn. A generative model of function growth explains hidden self-similarities
     across biological and social systems. arXiv preprint arXiv:2509.14468, 2025.
[30] David J Aldous. Stochastic models and descriptive statistics for phylogenetic trees, from Yule to today.
     Statistical Science, pages 23–34, 2001.
[31] Theodore Edward Harris et al. The theory of branching processes, volume 6. Springer Berlin, 1963.
[32] Albert-László Barabási and Réka Albert. Emergence of Scaling in Random Networks. Science,
     286(5439):509–512, 1999.
[33] Paul L Krapivsky and Sidney Redner. Organization of growing random networks. Physical Review E,
     63(6):066123, 2001.
[34] Elinor Ostrom. Do institutions for collective action evolve? Journal of Bioeconomics, 16(1):3–30, 2014.
[35] Hermann Haken. Synergetics: An Introduction: Nonequilibrium Phase Transitions and Self-Organization
     in Physics, Chemistry and Biology. Springer Series in Synergetics. Springer-Verlag, Berlin, Heidelberg,
     revised, enlarged ed. edition, 1983.
[36] Sidney Redner. A guide to first-passage processes. Cambridge University Press, 2001.
[37] Ralf Metzler and Joseph Klafter. The random walk’s guide to anomalous diffusion: a fractional dynamics
     approach. Physics Reports, 339(1):1–77, 2000.
[38] Martin T Barlow. Diffusions on fractals. In Lectures on Probability Theory and Statistics: Ecole d’Eté de
     Probabilités de Saint-Flour XXV—1995, pages 1–121. Springer, 2006.
[39] Elena Canovi, Philipp Werner, and Martin Eckstein. First-order dynamical phase transitions. Physical
     Review Letters, 113(26):265702, 2014.
[40] Jan Carl Budich and Markus Heyl. Dynamical topological order parameters far from equilibrium. Physical
     Review B, 93(8):085416, 2016.

                                                                                                              22

[41] Albert-László Barabási and Zoltán N Oltvai. Network biology: understanding the cell’s functional orga-
     nization. Nat. Rev. Genet., 5(2):101–113, February 2004.
[42] Aaron Clauset, Cosma Rohilla Shalizi, and Mark EJ Newman. Power-law distributions in empirical data.
     SIAM Review, 51(4):661–703, 2009.
[43] Uwe C Täuber. Critical Dynamics: a Field Theory Approach to Equilibrium and Non-equilibrium Scaling
     Behavior. Cambridge University Press, 2014.
[44] H. Akaike. A New Look at the Statistical Model Identification. IEEE Transactions on Automatic Control,
     19:716–723, January 1974.
[45] Tiziano Squartini, Francesco Picciolo, Franco Ruzzenenti, and Diego Garlaschelli. Reciprocity of weighted
     networks. Sci. Rep., 3(1):2729, 2013.
[46] Aaron Clauset, M. E. J. Newman, and Cristopher Moore. Finding community structure in very large
     networks. Physical Review E, 70:066111, Dec 2004.
[47] Phillip Bonacich. Some unique properties of eigenvector centrality. Soc. Networks, 29(4):555–564, October
     2007.
[48] Sanjay Jain and Sandeep Krishna. Large extinctions in an evolutionary model: the role of innovation and
     keystone species. Proceedings of the National Academy of Sciences, 99(4):2055–2060, February 2002.
[49] Dane Taylor, Sean A Myers, Aaron Clauset, Mason A Porter, and Peter J Mucha. Eigenvector-based
     centrality measures for temporal networks. Multiscale Model. Simul., 15(1):537–574, March 2017.
[50] Juvenal. Satires. ca. 2nd century CE. Satire VI, lines 347–348.
[51] Steven T Piantadosi. Zipf’s word frequency law in natural language: A critical review and future directions.
     Psychonomic Bulletin & Review, 21(5):1112–1130, 2014.
[52] Lord’s. Preamble to the Laws: Spirit of Cricket—The Laws of Cricket: Lord’s, 2025. https://www.lords.
     org/mcc/the-laws/preamble-to-the-laws-spirit-of-cricket.
[53] D J Watts and S H Strogatz. Collective dynamics of ‘small-world’ networks. Nature, 393(6684):440–442,
     June 1998.
[54] Quang H. Vuong. Likelihood ratio tests for model selection and non-nested hypotheses. Econometrica,
     57(2):307–333, 1989.

                                                                                                                23

                                    SUPPLEMENTARY MATERIALS



                         (a)                                  (b)




                         (c)                                   (d)




Supplementary Figure S1: Descriptive statistics for the interdependency network representations of the cricket rule
sets.

                                                                                                                   24




Supplementary Figure S2: In-degree, out-degree, in-weight and out-weight distributions for the 2019 cricket rule
set’s interdependency network.

                                                                                                                     25




Supplementary Figure S3: Clustering coefficient distributions of the interdependency networks [53].
Random and scale-free networks commonly exhibit a uniform clustering coefficient distribution, while hierarchical
networks commonly exhibit a power law clustering coefficient distribution. Top row: clustering coefficient distributions
for 1918, 1962 and 2019. Bottom: heatmap indicating the best model fit for clustering coefficient distribution over the
duration of the rule set. We find consistent evidence that the power-law model is a better fit for the data from 2000 to
2019 [54]. This transition suggests the emergence of a more hierarchical organization in the interdependency networks
over time.

                                                                                                                26




Supplementary Figure S4: Zipf-Mandelbrot fits for the rank-frequency distributions of the first 24 rule sets.

                                                                                                               27




Supplementary Figure S5: Zipf-Mandelbrot fits for the rank-frequency distributions of the last 20 rule sets.

                                                                   28




Supplementary Figure S6: Rule trees over the first 24 rule sets.

                                                                  29




Supplementary Figure S7: Rule trees over the last 20 rule sets.

                                                                                             30




Supplementary Figure S8: Depth distributions of the rule trees for the first 24 rule sets.

                                                                                            31




Supplementary Figure S9: Depth distributions of the rule trees for the last 20 rule sets.
