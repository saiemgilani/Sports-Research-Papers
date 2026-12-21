<!-- source: library/preprints/arXiv/2026/2026 - From Shots to Skills Rethinking Expected Goals through a Spatial Deep Cognitive Diagnostic Model - Yu et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.23717 -->
<!-- authors: Yue Yu, David Crandall, Guanyu Hu -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-21; equations, tables and figures are NOT preserved - consult the PDF for those -->

# From Shots to Skills: Rethinking Expected Goals through a Spatial Deep Cognitive Diagnostic Model

                                           From Shots to Skills: Rethinking Expected Goals through a Spatial
                                                           Deep Cognitive Diagnostic Model
                                                                      Yue Yu∗            David Crandall†              Guanyu Hu‡
arXiv:2612.23717v1 [stat.AP] 15 Dec 2026




                                                                                                Abstract
                                                       Understanding individual scoring ability in soccer requires distinguishing team opportunities,
                                                   individual shooting choices, and finishing ability. Conventional expected goals (xG) models
                                                   condition on observed shots, overlooking the information contained in shooting patterns for
                                                   estimating individual abilities. We propose a Spatial Deep Cognitive Diagnostic Model (SDCDM)
                                                   that jointly characterizes shooting style and finishing ability under informative shot selection. The
                                                   proposed framework integrates a spatial count model with a logistic response model to identify
                                                   five shooting style attributes and three spatially defined finishing attributes, whose dependence
                                                   is captured through two shared latent meta-attributes. We establish model identifiability and
                                                   demonstrate that ignoring informative shot selection can lead to model misspecification and
                                                   inconsistent estimation. An exact likelihood factorization facilitates efficient posterior compu-
                                                   tation via Hamiltonian Monte Carlo. Analyses of professional soccer data reveal substantially
                                                   greater temporal persistence in expected goals per 90 minutes than in goals above expectation,
                                                   with correlations of 0.79 and 0.19, respectively. Our model-based decomposition reveals that
                                                   differences among leading attackers are primarily associated with team context and individual
                                                   chance creation rather than finishing ability. The proposed SDCDM achieves competitive shot
                                                   outcome prediction across men’s and women’s competitions while improving team goal prediction
                                                   in men’s leagues, providing new statistical insights for player evaluation and recruitment.

                                           Keywords: Bayesian hierarchical modeling; Informative item selection; Latent attribute learning;
                                           Player evaluation; Soccer analytics


                                           1       Introduction
                                           Advances in sensing technologies and computer vision have enabled the collection of high-resolution
                                           tracking and event data in professional sports, creating new opportunities for statistical modeling
                                           and data-driven decision making (Pappalardo et al., 2019b; Kovalchik, 2023; Grieshop et al.,
                                           2025). In soccer, detailed spatiotemporal records of player movements, ball trajectories, and
                                           individual actions support methodological work in player evaluation, possession valuation, and
                                           tactical analysis (Decroos et al., 2019; Fernández et al., 2021). Within this literature, evaluating
                                           individual scoring ability remains a central problem for talent identification, player recruitment, and
                                           roster construction (Sarmento et al., 2018; Pantuso, 2017; McHale and Relton, 2018; Frost et al.,
                                           2025). Scoring performance reflects several interconnected factors: the quality of opportunities
                                               ∗
                                                 Department of Statistics, Indiana University; email: yyu3@iu.edu
                                               †
                                                 Department of Computer Science, Indiana University; email: djcran@iu.edu
                                               ‡
                                                 Department of Statistics and Probability, Michigan State University; email: huguanyu@msu.edu


                                                                                                    1
created by the team, the player’s ability to generate and select shooting opportunities, and the
player’s efficiency in converting those opportunities into goals. Conventional scoring summaries
conflate these components, making it difficult to separate persistent individual skill from team
context and random variation. This difficulty is especially pronounced in soccer, where goals are
rare, while shooting attempts occur much more frequently and provide rich spatial information
about individual tendencies. Modeling both where shots are taken and whether they are converted
is therefore needed to characterize individual scoring attributes.
    Expected goals (xG) is a widely used metric for evaluating scoring performance in soccer (Lucey
et al., 2015; Robberechts and Davis, 2020; Scholtes and Karakuş, 2024). By estimating the probability
of scoring given the location and context of an observed shot, xG places shooting opportunities of
different difficulty on a common scale. The difference between observed goals and cumulative xG is
often interpreted as a measure of individual finishing ability. Empirical studies, however, document
high variability in finishing performance and much stronger year-to-year persistence in shooting
frequency (McHale and Szczepański, 2014; Bajons and Kook, 2026). Conventional xG models
condition on realized shots and treat their locations as fixed, leaving the shot-generation process
unmodeled. From a statistical standpoint, this setting resembles preferential sampling in geostatistics
(Diggle et al., 2010), where observation locations depend stochastically on the underlying process
of interest. As Diggle et al. (2010) showed, when observation locations are informative, standard
conditional analyses that ignore the location-generating mechanism lose information and can yield
biased inference. In soccer, shot locations are not assigned exogenously. Players actively seek and
select shooting locations that reflect their spatial skills, physical attributes, and tactical roles. When
shooting tendencies and finishing ability share common underlying player attributes, observed shot
locations are informative about latent scoring skill. This dependence motivates a joint statistical
framework that models both the generation and conversion of shooting opportunities.
    Existing statistical work on scoring performance has focused mainly on estimating shot conversion
probabilities and individual finishing abilities. Early xG models established the value of incorporating
spatial coordinates and contextual shot features (Lucey et al., 2015; Robberechts and Davis,
2020). Subsequent studies introduced Bayesian hierarchical modeling, shrinkage estimation, and
counterfactual adjustment to account for player and contextual heterogeneity (Scholtes and Karakuş,
2024; Mahmudlu et al., 2026). Recent work has also examined systematic biases in xG models
and the statistical reliability of goals above expectation (Davis and Robberechts, 2026; Bajons and
Kook, 2026). In addition, Das and Mondal (2026) proposed a spatial hierarchical item response
framework that decomposes shot success into three sequential stages: avoiding a defensive block,
hitting the target, and beating the goalkeeper. Although these methods provide detailed descriptions
of conversion mechanics, they condition on realized shooting attempts. Because the shot-generation
mechanism remains outside the model, they cannot use the spatial information in shooting patterns
to improve estimation of latent player attributes.
    A complementary line of research examines the generation and spatial distribution of shooting
opportunities. Separating shot volume from conversion efficiency clarifies their relative contributions
to scoring (McHale and Szczepański, 2014), and related work on passing evaluation demonstrates
the value of modeling opportunity creation rather than conditioning solely on execution difficulty
(Szczepański and McHale, 2016). Recent possession-valuation frameworks combine the probability
of taking a shot with its conditional scoring probability (Pipping-Gamón et al., 2025). Outside
soccer, spatial point process, latent factor, and hierarchical models have been used to study shooting
tendencies and offensive styles in basketball and ice hockey (Thomas et al., 2013; Miller et al., 2014;


                                                    2
Franks et al., 2015; Sandholtz and Bornn, 2020; Hu et al., 2021; Jiao et al., 2021; Yin et al., 2022;
Qi et al., 2024). These studies highlight the importance of separating individual skill from team
and competitive context (Terner and Franks, 2021; Kovalchik, 2023). Still, little work has jointly
characterized interpretable shooting style and finishing attributes at the individual level, modeled
their dependence, and analyzed the statistical consequences of ignoring informative shot locations.
    From a methodological perspective, existing approaches have three main limitations. First,
conventional metrics reduce shooting ability to a single scalar, overlooking multidimensional spatial
preferences, shot characteristics, and region-specific finishing skills. Second, they do not fully separate
individual shooting tendencies from contextual factors such as playing time, team environment,
position, and game state. Third, conditional conversion models ignore the information contained
in the shot-generation process, which is a serious drawback in soccer because goal sparsity makes
finishing attributes hard to estimate reliably. Cognitive diagnostic models (CDMs) provide a
natural framework for multidimensional latent attributes, and recent deep CDMs capture structured
dependence among them (Gu and Xu, 2019, 2020; Gu, 2024; Lee and Gu, 2024). Standard CDMs,
however, treat observed items as given rather than modeling their selection. Work on informative
item selection and nonignorable missingness (Wang et al., 2012; Culpepper and Balamuta, 2017;
Liu and Wang, 2017; Pena et al., 2018), together with the preferential sampling framework of
Diggle et al. (2010), shows that ignoring informative observation mechanisms can lead to bias
and inefficiency. Existing methods do not directly address settings where the frequency, spatial
locations, and characteristics of observed items are jointly informative about multidimensional latent
attributes governing sparse binary outcomes. This gap motivates a joint spatial deep cognitive
diagnostic framework that accounts for contextual heterogeneity and links informative shot selection
to finishing outcomes through shared latent meta-attributes.
    To address these challenges, we propose a Spatial Deep Cognitive Diagnostic Model (SDCDM)
that jointly characterizes shooting style and finishing ability in soccer under informative shot selection.
The SDCDM consists of two linked components. The first component uses an exposure-adjusted
negative multinomial model with spatial Gaussian process effects to characterize the frequency
and spatial distribution of shooting attempts through five interpretable shooting style attributes,
adjusting for playing time, team environment, game state, position, and footedness. The second
component uses a logistic response model to characterize three spatially defined finishing attributes,
adjusting for shot characteristics, opponents, and goalkeepers. A deeper layer of two shared latent
meta-attributes, box threat and perimeter threat, captures the dependence between shooting style
and finishing ability. Unlike conditional approaches, the SDCDM models the informative shot-
generation process directly and borrows strength from frequently observed shooting patterns to
improve inference on finishing attributes when goals are sparse.
    Our methodological contributions are threefold. First, we extend deep cognitive diagnostic
models to settings with informative spatial item selection by integrating spatial count models with
hierarchical discrete latent variable models. The shared meta-attributes provide an interpretable
link between selection and response attributes, allowing frequent shooting attempts to inform sparse
finishing outcomes. Although motivated by soccer, this framework applies broadly to latent attribute
problems in which individuals generate or select their own items. Second, we establish sufficient
conditions for model identifiability without label switching and study the theoretical consequences
of ignoring informative item selection. Consistent with the preferential sampling bias identified by
Diggle et al. (2010), we prove that a likelihood conditional on observed items is misspecified when
selection and response attributes share common meta-attributes, which can lead to inconsistent


                                                    3
estimation of latent attribute prevalence and response parameters even as the number of individuals
increases. Third, we develop an efficient posterior computation procedure that combines Hilbert
space approximations to Gaussian processes (Solin and Särkkä, 2020; Riutort-Mayol et al., 2023)
with exact marginalization over discrete latent attribute configurations. This factorization enables
scalable posterior inference via the No-U-Turn sampler (Hoffman and Gelman, 2014) on large spatial
event datasets.
    From an application perspective, we analyze professional soccer data across men’s and women’s
competitions, multiple seasons, and three data providers: Wyscout, Impect, and StatsBomb. Our
results show that shooting tendencies are much more persistent than conventional finishing metrics,
with season-to-season correlations of 0.79 for expected goals per 90 minutes and 0.19 for goals
above expectation. The estimated latent meta-attributes exhibit strong temporal persistence and
agreement across data providers. Incorporating these attributes and team context improves out-of-
sample prediction of future scoring relative to predictions based on historical scoring rates alone. The
SDCDM also achieves competitive shot-level predictive accuracy and improves team goal prediction
in men’s competitions. Furthermore, we introduce a model-based decomposition of expected scoring
contributions into team context, individual chance creation, and finishing. In the English Premier
League, the average contribution of each finishing attribute does not exceed approximately 0.013
expected goals per 90 minutes, which is substantially smaller than the contributions of aerial threat
and central shooting tendencies. Team context and individual chance creation account for most
differences in expected scoring contributions among leading attackers. These findings suggest that
player evaluation and recruitment should emphasize persistent shooting profiles, chance-generation
ability, and fit with team environments rather than relying primarily on observed goals or goals
above expectation.
    The remainder of the paper is organized as follows. Section 2 introduces the motivating data and
practical questions. Section 3 presents the proposed SDCDM and posterior computation procedure.
Section 4 establishes model identifiability and the theoretical consequences of ignoring informative
item selection. Section 5 evaluates finite-sample performance through simulation studies. Section 6
presents empirical results from professional soccer event data, including model comparisons, answers
to the practical questions of Section 2, and multi-season shooting profiles of six prominent players.
Section 7 concludes with practical implications, limitations, and directions for future research.


2     Motivating data and practical questions
2.1   Motivating data
Our main analysis uses Wyscout’s event data for all 380 matches of the 2021/22 English Premier
League. The data record every shot with its location, the part of the body that struck it, how
the chance arose, and whether it scored, together with the lineups, substitutions, and goals from
which each player’s minutes can be rebuilt. Fits to further data from StatsBomb (StatsBomb, 2026),
Wyscout (Pappalardo et al., 2019b,a), and Impect (Impect, 2026) extend the analysis to other
leagues and seasons, to women’s soccer, and to other providers (Table 1), and 1,329 players are
linked across 2015/16 and 2017/18.
    We keep open-play shots, excluding penalties, direct free kicks, direct corners, and kick-off shots,
whose locations the laws of the game fix, and shots struck with other parts of the body or from
beyond 40 yards. Each shot is struck in one of three modes, with the strong (preferred) foot, the


                                                   4
Table 1: Event data sets: matches, open-play shots that enter the model, and outfield players. a Premier
League, La Liga, Serie A, Ligue 1, and Leverkusen’s Bundesliga matches. b The same four leagues and the
Bundesliga. c Five leagues; players counted by league. d 2018/19, 2019/20, 2020/21, and 2023/24; players
counted by season.

Data set                    Provider     Matches        Shots   Players   Goals per shot
Premier League 2021/22      Wyscout           380    8,658         495             0.108
Men’s leagues 2015/16a      StatsBomb       1,551   36,165       2,311             0.097
Men’s leagues 2017/18b      Wyscout         1,826   40,136       2,368             0.106
Women’s leagues 2023/24c    StatsBomb         771   19,244       1,415             0.107
FA WSL, four seasonsd       StatsBomb         457   11,283         948             0.111
Bundesliga 2023/24          Impect            306    7,686         461             0.112
Leverkusen 2023/24          StatsBomb          34      874         350             0.113


weak foot, or the head. Preferred feet, which Wyscout’s 2021/22 exports do not record, come from
Transfermarkt (dcaribou, 2026) and Wyscout’s 2017/18 records (Section A.2 of the Appendix). A
player’s position (defender, central midfielder, wide player, attacking midfielder, or forward) is the
formation role held longest. Three zones divide the attacking area. The central zone is the part of
the penalty area within the width of the goal area, the wide zone the rest of the penalty area, and
the outside zone everything beyond it, where headers are so rare that we treat them as structural
zeros. Shots are counted on a grid of 2-yard cells covering the 40 yards in front of goal, with cell
edges on the lines of the penalty and goal areas so that each cell lies in one zone (Figure 3(a)). In
total, 8,658 of the 9,140 recorded Premier League shots enter the model.
    A player’s opportunity to shoot depends on time on the pitch and on the state of the match.
We therefore rebuild each player’s minutes for each team in ten game states, which cross five classes
of score difference (≤ −2, −1, 0, +1, and ≥ 2) with play before or after the 75th minute. The
conversion model adjusts for how each chance arose, through the assist and its delivery, rebounds,
how the possession began, and the match context (home, late game, and score difference). Each
provider adds its own covariates, such as the open share of the goal mouth from StatsBomb’s freeze
frames (Pipping-Gamón et al., 2025) (Section A.4), and none of the covariates is a function of
location alone.
    To check that providers record the same shots in the same way, we pair the shots of matches
that two of them recorded: the 2018 World Cup and Euro 2020 for StatsBomb and Wyscout, and
Leverkusen’s 2023/24 Bundesliga matches for StatsBomb and Impect. The providers agree on
goals, headers, and the shooting foot in 99.1–100% of paired shots, although Wyscout omits a fifth
to a quarter of central headers, so fits that pool providers include provider offsets by zone and
mode (Section A.5). With the inputs checked, the shots themselves show a pattern that shapes the
questions of this paper.

2.2   Practical questions
In 2021/22, Heung-Min Son outscored his Tottenham teammate Harry Kane by 22 open-play goals
to 13, from 80 open-play shots against Kane’s 116. Was Son the better finisher that season, or the
luckier one? Part of the answer lies in how consistently shooting habits and finishing outcomes
repeat from one season to the next (Figure 1). Among the 736 players with at least five shots and
ten matches in both the 2015/16 StatsBomb data and the 2017/18 Wyscout data, expected goals


                                                    5
 Season measures                                                                                              r [95% interval]
    Goals above expectation                                                                                   0.19 [0.08, 0.29]
    Shots per 90 above expectation                                                                            0.43 [0.34, 0.51]
    xG per 90                                                                                                 0.79 [0.76, 0.83]
 Meta-attributes
    Box threat                                                                                                0.76 [0.72, 0.80]
    Perimeter threat                                                                                          0.75 [0.71, 0.79]
 Style attributes
     Central-box shooting                                                                                     0.46 [0.39, 0.52]
     Wide-box shooting                                                                                        0.55 [0.50, 0.60]
     Long-range shooting                                                                                      0.62 [0.57, 0.67]
     Aerial threat                                                                                            0.72 [0.67, 0.77]
     Two-footed shooting                                                                                      0.40 [0.32, 0.47]
 Finishing attributes
     Central finishing                                                                                        0.14 [0.05, 0.22]
     Wide-angle finishing                                                                                     0.70 [0.66, 0.75]
     Long-range finishing                                                                                     0.71 [0.66, 0.75]

                                         0              0.25             0.5             0.75             1
                                             Correlation between two seasons of the same players
       Men's leagues, StatsBomb 2015/16 → Wyscout 2017/18 (736 players), with its 95% bootstrap interval
              Each attribute in its own color, as in the other figures; season measures and meta-attributes in black


Figure 1: Persistence from one season to the next in the men’s leagues: the Pearson correlation, with a 95%
bootstrap interval, between the 2015/16 (StatsBomb) and 2017/18 (Wyscout) values of the 736 players with
at least five shots and ten matches in both seasons, listed on the right. The season measures are goals above
expectation, shots per 90 minutes above what position, team, and game state predict, and expected goals
(xG) per 90 minutes, drawn in black with the meta-attributes; the attribute rows are posterior probabilities
under the model of Section 3, each fine attribute in the color it carries in the other figures. Expected goals
per 90 minutes and shots above expectation repeat at 0.79 and 0.43, goals above expectation at only 0.19,
the style attributes at 0.40 to 0.72, the meta-attributes at 0.75 and 0.76, and central finishing at 0.14.


per 90 minutes correlate at 0.79 [0.76, 0.83] across the two seasons. Shots per 90 minutes above
what position, team, and game state predict also repeat, with a correlation of 0.43 [0.34, 0.51].
Goals above expectation, in contrast, correlate at only 0.19 [0.08, 0.29]. The same gap appears in
each of three pairs of FA Women’s Super League seasons (Figure F.1 of the Appendix).
    Where and how often a player shoots therefore repeats from season to season, whereas finishing,
summarized in the usual way, barely does. These findings imply that, over a single season, goals
alone reveal little about a player’s finishing, whereas shot choices reveal much more. Hence, a model
of the shot generation process together with the outcomes can let the steadier information inform
the sparser one. The Spatial Deep Cognitive Diagnostic Model (SDCDM) of Section 3 is such a
model, and Section 6.2 uses it to answer three questions.
Q1. What do shot choices reveal about a player’s type, and does it persist across seasons?
Q2. How much does finishing change a player’s goals under informative shot selection?
Q3. How do expected goals divide into team context, chance creation, and finishing?




                                                                6
3     Spatial Deep Cognitive Diagnostic Model (SDCDM)
Section 2 showed that shot-selection patterns persist across seasons while goal totals exhibit high
sampling variability. Four statistical features of soccer shooting data govern the design of our
model. First, a regular player scores only a handful of goals from a few dozen shots in a season, so
conversion data alone provide weak information about finishing skill. Second, shot volume depends
on playing time, team strength, game state, and position, which are nuisance factors relative to
shooting style. Third, scoring probability varies sharply over a few yards, requiring fine-scale spatial
baselines. Fourth, players select their own chances, and those who seek out particular chance types
may also convert them at different rates, making shot selection informative for finishing. Unlike
conventional expected-goals or conversion-only models that condition on observed shots, the Spatial
Deep Cognitive Diagnostic Model (SDCDM) jointly models the shot-generation process and the
conditional conversion outcomes.
    The SDCDM is a hierarchical deep cognitive diagnostic model (Gu, 2024) with three linked
layers (Figure 2): a spatial count layer governed by five shooting-style attributes on top of smooth
league-wide spatial fields, a conditional conversion layer governed by three finishing attributes, and
a deep layer of two meta-attributes linking the two blocks so that plentiful shot counts borrow
strength for sparse goals. Whereas a conventional diagnostic model assumes an examinee responds
to a fixed set of items, here each player’s count process generates the items on which conversion is
observed.

3.1    Data structure, latent attributes, and joint likelihood
Data and latent attributes. We index players by i = 1, . . . , I. Player i has position P (i) ∈
P = {DEF, MID, WIDE, AM, FWD}, preferred foot fi ∈ {−1, 0, 1} (left, two-footed or unknown,
and right), and exposure Titg ≥ 0 (in minutes) for team t in game state g ∈ G, one of the ten states
of Section 2.1. The 40 yards in front of goal are partitioned into a 2-yard grid C. Each cell c ∈ C
belongs to one zone z(c) ∈ {1, 2, 3} (central box, wide box, or outside the box) and lies on one
side of the goal’s center line, ς(c) ∈ {−1, 1}. Each shot is taken in one of three modes u ∈ {1, 2, 3}
(strong foot, weak foot, or head). Let B denote the set of admissible cell–mode bins (c, u), excluding
the structural zeros with z(c) = 3 and u = 3 (headers outside the box). Let Nitgcu be player i’s
shot count for team t in game state g from bin (c, u), let Ni collect all counts for player i, and let
Ni = t,g,c,u Nitgcu .
       ∑︁

    For each realized shot m ∈ Mi taken by player i (with |Mi | = Ni ), we observe its continuous
location sm ∈ R2 , cell c(m), zone z(m), mode u(m), standardized shot-level covariates xm , opposing
team o(m), opposing goalkeeper h(m), and binary goal indicator Ym ∈ {0, 1}, collected in Yi . For
any location s, let d(s) ∈ R3 denote the standardized distance from the center of the goal, its
logarithm, and the angle subtended by the goal mouth.
    Each player is characterized by a latent binary attribute vector Ai = (Si , Fi ) ∈ {0, 1}8 , parti-
tioned into five shooting-style attributes Si = (Si1 , . . . , Si5 )⊤ ∈ {0, 1}5 (central-box shooting, wide-box
shooting, long-range shooting, aerial threat, and two-footed shooting) and three finishing attributes
Fi = (Fi1 , Fi2 , Fi3 )⊤ ∈ {0, 1}3 (central, wide-angle, and long-range finishing). Binary attributes map
directly to discrete scouting profiles while pooling shots across zones that require distinct motor
skills. In cognitive diagnostic terminology, the known binary loading vectors qS (z, u) ∈ {0, 1}5 and
qF (z, u) ∈ {0, 1}3 define the Q-matrix mapping each zone–mode pair (z, u) to the attributes it
activates (Table 2). Headers activate no finishing attribute (qzF (z, 3) = 0 for all z), because their


                                                      7
                           Count block: shots Nitgcu by 2-yard cell c and mode u (strong foot, weak foot, header),
                                               over Titg minutes for team t in game state g
                                                                            (︁                )︁
                                     Nitgcu    |     Si , ω i   ∼   Poisson ωi Λitgcu (Si ) ,      ωi    ∼   Gamma(ϱ, ϱ)
                                                                                                                  ∑︁5             (︁          )︁
                       log Λitgcu (S) = log Titg + au (c) + team, state, position, and side terms +                     τ qS
                                                                                                                     k=1 k k
                                                                                                                                       z(c), u Sk
                                                                                                                                         τk
                          Central-box                                       Wide-box                Long-range                Two-footed
                                                     Aerial
                          shooting Si1                                     shooting Si2            shooting Si3              shooting Si5
                                                   threat Si4
                           central box,                                      wide box,              outside the                 weak foot,
                                              headers in the box
                            all modes                                        all modes              box, footed                 every zone

                                                                    Deep layer
        shots taken




                                                                   Ai = (Si , Fi )                 Perimeter
                                     Box threat
                                                                 Pr(wi = w) = πw                    threat
                                        wi1                     Pr(Aik = 1 | wi = w)                  wi2
                                                                = σ(ηk0 + ηk1 wpa(k) )

                                                                                                              Long-range
                                        Central                                           Wide-angle
                                                                                                             finishing Fi3
                                     finishing Fi1                                       finishing Fi2
                                                                                                                  outside the
                                  central box, footed                                wide box, footed
                                                                                                                  box, footed

                                                                                                                        βz
                                     Conversion block: goals Ym ∈ {0, 1} on realized shots m ∈ Mi
                                                   Ym      |    Fi , M i   ∼     Bernoulli(θm )
                                                                                                       (︁         )︁
                      logit(θm ) = α0 +d(sm )⊤ ϑ0 +Z0 (sm )+εu(m),z(m) +xm
                                                                         ⊤ γ −δ                    F
                                                                               o(m) −κh(m) +βz(m) qz(m) z(m), u(m) Fz(m)



Figure 2: The Spatial Deep Cognitive Diagnostic Model (SDCDM). The count block (top) models a player’s
shots by 2-yard cell and mode, with minutes as exposure, and the conversion block (bottom) models the goals
on the shots the player takes (dashed arrow). Arrows run from the two meta-attributes of the deep layer to
their children, and from each style and finishing attribute, through its lift τk or βz , to the block whose data
measure it. Under each attribute are the zones and modes in which it acts, and its color is the one it keeps in
every figure. Because every finishing attribute shares its parent with style attributes, a player’s shots inform
the player’s finishing.

Table 2: Attributes that a shot activates, by zone and mode, defining qS (z, u) and qF (z, u). Headers from
outside the box are structural zeros.

Zone                             Strong foot (u = 1)                  Weak foot (u = 2)                                 Header (u = 3)
Central (z = 1)                  central-box shooting;                central-box and two-footed                        central-box shooting
                                 central finishing                    shooting; central finishing                       and aerial threat
Wide (z = 2)                     wide-box shooting;                   wide-box and two-footed                           wide-box shooting
                                 wide-angle finishing                 shooting; wide-angle finishing                    and aerial threat
Outside (z = 3)                  long-range shooting;                 long-range and two-footed                         —
                                 long-range finishing                 shooting; long-range finishing


outcomes depend heavily on the delivery and aerial duel. At the top of the hierarchy, two binary
meta-attributes wi = (wi1 , wi2 )⊤ ∈ {0, 1}2 (box threat and perimeter threat) serve as parents of the
eight fine attributes: wi1 is the parent of central-box shooting, aerial threat, and central finishing,
while wi2 is the parent of the remaining five. We write pa(k) ∈ {1, 2} for the parent of fine attribute
k ∈ {1, . . . , 8} and Q(2) ∈ {0, 1}8×2 for the corresponding incidence matrix.




                                                                                 8
Joint likelihood. Given a player’s latent profile Ai = (Si , Fi ), the joint distribution of shot
counts and goal outcomes factorizes as

                                 p(Ni , Yi | Ai ) = p(Ni | Si ) p(Yi | Mi , Fi ),                    (1)

where the count block depends only on Si and the conversion block depends only on Fi and the
realized shot characteristics Mi . Both blocks adopt an additive (main-effects) cognitive diagnostic
specification on their respective link scales.

Count block. Given Si and a player-specific multiplicative frailty ωi > 0, player i’s shot counts
are conditionally independent Poisson variables,

                      Nitgcu | Si , ωi ∼ Poisson ωi Λitgcu (Si ) ,          ωi ∼ Gamma(ϱ, ϱ),        (2)
                                                 (︁               )︁


with log-intensity

                          log Λitgcu (S) = log Titg + ψt + ξg,z(c) + au (c) + ρP (i),z(c)
                                                                  5                                  (3)
                                            + νP (i) fi ς(c) +
                                                                 ∑︂
                                                                       τk qkS z(c), u Sk .
                                                                            (︁       )︁

                                                                 k=1

Here log Titg is an exposure offset placing intensities on a per-minute scale; ψt is a team effect;
ξg,z shifts zone-specific shot rates by game state; au (c) is a smooth spatial baseline for mode u
(Section 3.2); ρP,z is a position-by-zone offset; and νP fi ς(c) captures footedness-by-side preference.
For identifiability, we impose t ψt = 0, ξg0 ,z = 0 for the reference state g0 (level score before the
                                  ∑︁

75th minute), and ρMID,z = 0 for all z. Because ρP,z adjusts for position in each zone, the three
zone-shooting attributes measure how a player’s spatial mix departs from peers in the same position,
whereas aerial threat and two-footed shooting (which have no mode-specific position offsets) measure
absolute striking tendencies. Holding style attribute k multiplies the intensity of every activated bin
by eτk , where τk > 0 is its lift.
    The gamma frailty ωi , with E(ωi ) = 1 and Var(ωi ) = ϱ−1 , absorbs unmodeled player-level shot
volume (such as tactical license to shoot) so that Si reflects the spatial and modal composition of
shots rather than raw volume. Omitting ωi forces volume into Si , altering the posterior profiles
of 51% of regular players and degrading leave-one-player-out (LOO) predictive fit (Vehtari et al.,
2017) by 78 ± 23 (Section E.7 of the Appendix). Integrating out ωi analytically yields a negative
multinomial likelihood for player i’s counts:

                                     Γ(ϱ + Ni )    ϱϱ          ∏︂ Λitgcu (S)Nitgcu
                      Lcount (S) =                                                 ,                 (4)
                       i
                                       Γ(ϱ) {ϱ + Λi (S)}ϱ+Ni t,g,c,u  Nitgcu !

where Λi (S) =    t,g,c,u Λitgcu (S).
                 ∑︁


Conversion block. Conditional on Fi and the realized shots Mi , the goal indicators Ym are
independent Bernoulli variables with

         logit Pr(Ym = 1 | Fi = F, Mi ) = α0 + d(sm )⊤ ϑ0 + Z0 (sm ) + εu(m),z(m) + xm
                                                                                     ⊤
                                                                                       γ
                                                                                                     (5)
                                                 − δo(m) − κh(m) + βz(m) qz(m)
                                                                          F               (︁    )︁
                                                                               z(m), u(m) Fz(m) ,


                                                         9
with identifiability constraints ε1,z = 0 for all z (strong foot as reference), o δo = 0, and h κh = 0.
                                                                            ∑︁              ∑︁

The first seven terms specify baseline chance difficulty: an intercept, geometric features, the smooth
population conversion field Z0 (Section 3.2), weak-foot and header offsets, shot-level covariates, and
opponent and goalkeeper effects. Holding the finishing attribute for zone z adds its lift βz > 0 to
the log-odds of every footed shot from that zone, serving as a zone-specific, model-based counterpart
to goals above expectation. Let Lconv      (F) = m∈Mi Pr(Ym | Fi = F, Mi ) denote the resulting
                                                    ∏︁
                                       i
conversion likelihood. Conditional independence across shots rules out hot-hand dynamics. Given a
shot’s recorded location, mode, and covariates, its outcome depends on the player only through Fi ,
an assumption that Simulation 3 violates on purpose with a chance quality that the covariates do
not record (Section 5).

3.2   Deep latent layer and spatial Gaussian-process fields
Given Ai , the count and conversion blocks treat style and finishing attributes separately and leave
the spatial baselines au (c) and Z0 unspecified. We now introduce the deep layer that links the two
sets of attributes and specify smooth Gaussian-process fields for the spatial baselines.

Deep layer. Collapsing style and finishing into a single attribute per zone would allow the far
more numerous shot counts to dominate estimation, turning each attribute into a shot-location
indicator (Section 6.1). Keeping Si and Fi distinct while linking them through wi ∈ {0, 1}2 allows
the data to determine how strongly shot selection informs finishing. Conditional on wi , the eight
fine attributes are independent:

         Pr(wi = w) = πw ,        Pr(Aik = 1 | wi = w) = σ ηk0 + ηk1 wpa(k) ,        ηk1 > 0,       (6)
                                                             (︁               )︁


where σ(x) = (1 + e−x )−1 and w∈{0,1}2 πw = 1. Equation (6) defines a reparameterized deep
                                  ∑︁

layer (Gu, 2024) over 28 = 256 attribute profiles using only 19 parameters (3 free probabilities in
πw , plus ηk0 and ηk1 for k = 1, . . . , 8), compared with 255 for an unrestricted distribution. Each
meta-attribute has at least three children, satisfying the structural condition for identifiability of
the deep layer (Section 4). The positivity constraints ηk1 > 0, τk > 0, and βz > 0 also eliminate
label switching. When ηk1 = 0 for the three finishing attributes, Fi is independent of Si and the
conversion block reduces to the conversion-only model of Section 4.2.
    Empirically, the two meta-attributes recover player types that persist across seasons (Section 6.2),
whereas a single meta-attribute worsens LOO fit by 37 ± 8 and alters 78% of profiles (Section E.7);
an unrestricted 255-parameter profile distribution yields similar lifts (Section 6.1). Position enters
only through ρP,z because allowing πw to vary by position destroys identifiability (Section C.5).

Hilbert-space Gaussian-process spatial fields. Scoring probability changes steeply over
short distances: in the 2021/22 English Premier League, open-play shots yielded 0.19 goals per
shot in the central zone versus 0.065 in the wide zone and 0.042 outside the box, and within the
central zone alone, 0.33 inside the goal area versus 0.12 from 12 to 18 yards (Figure 3(a)–(b)).
Because players differ in where they shoot within a zone, coarse zone-level baselines would confound
intra-zone location with style and finishing. We therefore model the mode baselines in (3) as
au (c) = αu + d(c)⊤ ϑu + Zu (c), combining a mode intercept, the geometry of cell c’s center, and a
smooth spatial field Zu , and include an analogous smooth conversion field Z0 (s) in (5).



                                                  10
    Each field (Zu for u = 1, 2, 3 and Z0 ) is a zero-mean Matérn-3/2 Gaussian process approximated
via a Hilbert-space basis expansion (Solin and Särkkä, 2020; Riutort-Mayol et al., 2023) on a padded
rectangular domain [−L1 , L1 ] × [−L2 , L2 ], with depth s1 centered on the middle of the area and
lateral coordinate s2 on the goal’s center line:
                     J1 ∑︂
                        J2
                                   √︃
                                         (︁√︂                                                                       i.i.d.
          Zu (s) =                              λj1 + λ̃j2 ϕj1 (s1 ) ϕ̃j2 (s2 ) ζu,j1 ,j2 ,            ζu,j1 ,j2 ∼ N (0, 1),      (7)
                     ∑︂                                     )︁
                                        Su
                     j1 =1 j2 =1

where Su (·) is the spectral density of the Matérn-3/2 kernel with field-specific marginal variance
and length-scale, and (λj1 , ϕj1 ) are the Dirichlet Laplacian eigenpairs in depth. To enforce left–right
symmetry about the goal’s center line so that lateral preference enters solely through footedness and
position, we retain only the even (cosine) Laplacian eigenpairs (λ̃j2 , ϕ̃j2 ) in the lateral coordinate.
We use (J1 , J2 ) = (30, 16) for each Zu and (32, 18) for Z0 , selected by LOO cross-validation. Because
only 404 of the 800 grid cells contain any shot, the Gaussian process borrows strength across adjacent
cells while remaining linear in ζ, enabling efficient Hamiltonian Monte Carlo sampling. Replacing
the smooth fields with zone–mode intercepts (retaining d) worsens LOO fit by 2,468 ± 135 and
changes 39% of player profiles; using 3-yard cells whose boundaries misalign with the goal area
changes 54% of profiles (Section E.7).

3.3    Marginal likelihood, priors, and posterior computation
Factorized marginal likelihood and priors. Combining (1), (4), (5), and (6) and summing
out the discrete latent variables (wi , Si , Fi ) gives player i’s marginal likelihood:
                                        {︂                                          }︂{︂                                     }︂
          Li (Θ) =                                    Pr(S | w) Lcount (S)                           Pr(F | w) Lconv (F) ,        (8)
                         ∑︂                   ∑︂                                           ∑︂
                                   πw                            i                                              i
                     w∈{0,1}2            S∈{0,1}5                                      F∈{0,1}3

where Θ collects all continuous parameters, and the full marginal likelihood is L(Θ) = Ii=1 Li (Θ).
                                                                                                                             ∏︁

Because Si and Fi are conditionally independent given wi and govern disjoint data blocks, summing
over the 28 = 256 attribute profiles factorizes into 25 = 32 count evaluations and 23 = 8 conversion
evaluations per player (Section C.2 of the Appendix).
     We assign weakly informative priors to all continuous parameters (full specification in Table C.1).
Half-normal priors enforce τk > 0, βz > 0, and ηk1 > 0. Team, opponent, and goalkeeper effects
(ψt , δo , κh ) receive hierarchical zero-sum normal priors with half-normal scale hyperparameters. The
deep-layer intercepts ηk0 receive N (0, 1) priors to prevent boundary degeneracy in which a rare
finishing attribute with a large lift and a common attribute with a small lift produce nearly identical
goal likelihoods. Because the frailties ωi are integrated out in (4) and the latent profiles are summed
out in (8), the resulting posterior is defined solely over Θ:
                                              I                         8                       5              3
                                                   Li (Θ) × p(π)             p(ηk0 ) p(ηk1 )         p(τk )         p(βz )
                                             ∏︂                        ∏︂                      ∏︂             ∏︂
                  p(Θ | N, Y) ∝
                                             i=1                       k=1                     k=1            z=1
                                                                                                                                  (9)
                                                                  3
                                             × p(ϱ) p(Z0 )             p(Zu ) × p(ψ) p(δ) p(κ) p(Θ0 ),
                                                                 ∏︂

                                                                 u=1

where p(Z0 ) and p(Zu ) are the Hilbert-space Gaussian-process priors (including amplitudes and
length-scales), p(ψ), p(δ), and p(κ) are the hierarchical priors above, and Θ0 collects the remaining
coefficients (αu , ϑu , ξg,z , ρP,z , νP , α0 , ϑ0 , εu,z , and γ) with independent normal priors. Algorithm 1
summarizes the computation.

                                                                       11
 a Observed open-play shots per 2-yard cell                            b Observed goals per 2-yard cell




           One cell: 2 × 2 yards                                                 Sides of the central zone; rest of the box: wide zone

     Shots per cell, 8,658 in all                                         Goals per cell, 935 in all

       0        1     2–3    4–7    8–15 16–31 32–63 64–93                  0        1    2      3–4    5–8 9–16 17–23

 c Strong foot                           Weak foot                        Headers                           d Goal probability
     0.68 shots per 90 in all            0.20 shots per 90 in all         0.22 shots per 90 in all              Of a strong-foot shot




     Expected shots per 90 minutes from each cell (log scale)                                                   Probability (log scale)

 0.00001                              0.0001                            0.001                                   0.01   0.03   0.1       0.3

 e    Central-box shooting          Wide-box shooting          Long-range shooting            Aerial threat            Two-footed shooting
           every shot                   every shot                 footed shots                  headers                 weak-foot shots
         ×2.9 (τ = 1.06)              ×3.3 (τ = 1.19)             ×2.9 (τ = 1.06)             ×7.2 (τ = 1.97)             ×2.3 (τ = 0.83)




Figure 3: How the SDCDM uses space in the 2021/22 Premier League. (a, b) The 8,658 open-play shots
that enter the model and their 935 goals, per cell of the model’s 2-yard grid up to 40 yards from goal (gray
cells have none). (c) Expected shots per 90 minutes from each cell for the league’s outfield players, with
attributes held at the population’s distribution under the deep layer, by mode (0.68 strong-foot shots, 0.20
weak-foot shots, and 0.22 headers per 90 minutes in all; headers from outside the penalty area are structural
zeros), and (d) the probability that a strong-foot shot with average covariates is scored against an average
opponent and goalkeeper: posterior means of the smooth Hilbert-space Gaussian-process fields on the same
cells, on log scales. (e) Holding a style attribute multiplies the shot rate in its tinted zone, for the modes
named, by eτ , from 2.3 for two-footed shooting to 7.2 for aerial threat, and a finishing attribute adds β = 0.32,
0.20, or 0.53 to the log-odds of footed shots from its zone. Dashed lines mark the sides of the central zone;
the rest of the penalty area is the wide zone, and the area beyond it the outside zone.




                                                                     12
Algorithm 1 Marginalized No-U-Turn sampling for the SDCDM
Input: counts Nitgcu and exposures Titg ; shots (sm , u(m), xm , Ym ); the basis functions of (7) at the
    cell centers and the shot locations
 1: Store each player’s total Ni and the counts Kik of shots that activate style attribute k
 2: function LogPosterior(Θ)
 3:     Evaluate the fields Zu at the cell centers and Z0 at the shot locations by (7)
 4:     for each shot m do
 5:         Compute the attribute-free log intensity of the shot’s bin
 6:         Compute the log-odds χm with no finishing attribute and the gain from the lift βz(m)
 7:     end for
 8:     for each player i do
 9:         Sum the log intensities, log Lconv
                                           i   (0), and the gains Diz over the player’s shots
10:         Sum the attribute-free intensities of the player’s bins into eight zone–mode totals
11:         for each style profile S ∈ {0, 1}5 do
12:             Compute log Lcount
                               i    (S) by (4) from these sums, Ni , and Kik
13:         end for
14:         for each pattern w ∈ {0, 1}2 do
                Form log S Pr(S | w) Lcount    (S) and the logarithm of (10)
                         ∑︁
15:                                      i
16:         end for
17:         log Li (Θ) ← the log-sum-exp over w of log πw plus both terms                          ▷ (8)
18:     end for
        return i log Li (Θ) + log p(Θ)                                                             ▷ (9)
                 ∑︁
19:
20: end function
21: Start each of four chains at the median of 15 draws from the prior
22: Warm up for 1,000 iterations, adapting the step size and the two-block mass matrix
23: for each sampling iteration d = 1, 2, . . . do
24:     Draw Θ(d) by a NUTS transition, with the gradient of LogPosterior by automatic
    differentiation
25: end for
26: for each of the evenly spaced draws used in the summaries do
27:     Compute every player’s conditional profile probabilities, as in (11)
28: end for
29: Average the conditional probabilities, and the quantities derived from them, over these draws



Marginalized NUTS sampling. We sample Θ from (9) in double precision using the No-U-Turn
sampler (NUTS; Hoffman and Gelman, 2014) in NumPyro (Phan et al., 2019). Because NUTS
requires a differentiable target, exact marginalization in (8) avoids alternating Gibbs updates of
discrete profiles with gradient steps and simplifies gradient evaluation. In particular, because each
footed shot activates only its zone’s finishing attribute, the sum over finishing profiles has a closed




                                                  13
form:
                                                         3
                    Pr(F | w) Lconv (F) = Lconv (0)             1 − ϖ5+z (w) + ϖ5+z (w) eDiz ,
               ∑︂                                       ∏︂ {︁                                 }︁
                               i           i
                F                                       z=1
                                                                                                        (10)
                    Diz =                     Ym βz − log{1 + eχm +βz } + log{1 + eχm } ,
                                 ∑︂        [︁                                            ]︁

                                m∈Mi :
                            z(m)=z, u(m)̸=3

where ϖ5+z (w) = Pr(Fz = 1 | w) is the probability (6) of fine attribute 5 + z, χm is the log-odds of
shot m in (5) with all finishing attributes off, and Diz is the log-likelihood gain on player i’s footed
shots from zone z when Fz = 1. Once attribute-free terms are summed over a player’s shots and
bins, Lcount
        i    (S) for each of the 32 style profiles requires only Ni , the counts Kik of shots activating
style attribute k, and the eight zone–mode totals of attribute-free intensities (Section C.2). Each
log-posterior evaluation therefore needs one pass over the shots and 32 × 4 terms per player, yielding
gradients up to 7.8 times faster than full 256-profile enumeration (Simulation 4, Section C.6).
    Four chains are initialized at the median of 15 prior draws and run for 1,000 warm-up iterations,
adapting the step size to a target acceptance probability of 0.85 and estimating the mass matrix,
with trajectories capped at a tree depth of 8. The mass matrix is dense in two blocks and diagonal
elsewhere: one block couples the conversion intercept, geometry coefficients, mode offsets, and
finishing lifts with the deep-layer parameters (capturing the lift–prevalence trade-off), while the
second couples the count intercepts, geometry coefficients, position and side effects, style lifts,
and frailty shape. A single dense matrix over all parameters cannot be estimated reliably during
warm-up and fails to mix on simulated data (largest R     ˆ︁ of 2.03). Team, opponent, and goalkeeper
effects and field weights are parameterized in non-centered form, and positivity constraints prevent
label switching. On the 2021/22 data, the slowest SDCDM parameter achieves 0.36 effective draws
per draw, compared with 0.21 to 0.25 for a continuous joint model sampling 3,960 player effects
(Figure C.1). Full sampler settings appear in Section C.3.

Rao–Blackwellized posterior summaries and convergence. Given a posterior draw Θ,
the marginalization terms directly yield each player’s exact conditional distribution over the four
meta-attribute patterns and 32 style profiles, with each finishing-attribute probability in closed
form:
                                                                              ϖ5+z (w) eDiz
        Pr(Fiz = 1 | Ni , Yi , Θ) =        Pr(wi = w | Ni , Yi , Θ)                                     (11)
                                      ∑︂
                                                                                                    ,
                                       w                               1 − ϖ5+z (w) + ϖ5+z (w) eDiz

where the pattern probabilities are the normalized terms of (8). A player’s shot counts enter through
these pattern probabilities, shifting posterior weight toward patterns under which the corresponding
finishing attribute is more common. By the law of total variance, averaging these conditional
probabilities over retained draws Θ(d) reduces Monte Carlo error relative to averaging sampled
profiles: across the 326 regular players in the 2021/22 English Premier League (at least 900 minutes),
averaging over 200 evenly spaced draws lowers the median Monte Carlo standard error from 0.035
to 0.015 for finishing attributes and from 0.020 to 0.004 for style attributes (Section C.4). We
apply the same Rao–Blackwellized averaging across 1,000 evenly spaced draws for expected goals,
their decompositions, contrasts, and shot swaps, reporting equal-tailed 95% posterior intervals. For
posterior predictive checks, we draw each player’s style profile from its conditional distribution and
the frailty from Gamma{ϱ + Ni , ϱ + Λi (S)}.


                                                       14
    Every fit of an identified model to the real data achieves rank-normalized R   ˆ︁ ≤ 1.01, bulk and tail
effective sample sizes of at least 400 (Vehtari et al., 2021), and zero divergent transitions (Section C.3
and Figure C.1). In Simulation 1, nominal 95% intervals cover true structural parameters in 93% to
100% of replicates, except for the conversion intercept at the smallest finishing lift (86%, Section D.2).
These diagnostics show that the sampler explores the posterior reliably. Whether the law of the
data identifies the attributes is a separate question, which we answer next in Section 4.


4     Identifiability
The posterior summaries of Section 3.3 can be read as player profiles only if the data pin down the
attributes and parameters of the Spatial Deep Cognitive Diagnostic Model (SDCDM), with no label
switching. Section 4.1 shows that they do, except for two quantities that none of our results use.
Section 4.2 then shows what a model loses when it ignores informative shot selection.

4.1    Identifiability of the SDCDM
For a single player of a given position and preferred foot, each combination r = (t, g, o, h) of team,
game state, opponent, and opposing goalkeeper is a row, observed over Tr > 0 minutes. Every
shot in row r falls into a bin b ∈ B and has a mark υ = (s, x), its exact location and covariates,
drawn from a distribution Mrb . Given the attributes (S, F) and a frailty ω, the counts Nrb are
independent Poisson variables with means ωΛrb (S), the marks are independent draws from Mrb ,
and the outcomes are Bernoulli with goal probabilities (5), a generative form of the likelihood of
Section 3.3 (Section B.1).
(A1) Positivity. βz > 0, τk > 0, and ηk1 > 0 for every zone, style attribute, and fine attribute, so
      that holding any attribute or meta-attribute raises what it governs.
(A2) Design support. B includes strong-foot bins in every zone, header bins in the central zone,
      and weak-foot bins in at least one zone, so that shots measure each style attribute.
(A3) Deep layer. Up to a permutation of its rows, Q(2) contains three copies of the 2 × 2 identity
      matrix (Gu, 2024): each meta-attribute has at least three children of its own.
(A4) Conversion design. (a) In some row and bin, no linear combination of the covariates other
      than late game and score difference is a function of the location; that is, their conditional
      covariance given s, averaged over s, is positive definite. Late game and score difference are
      fixed within a row by its game state, and their differences between rows that differ only in
      the game state span their space. (b) Within each zone, the location distributions of shots in
      different modes, and of shots in rows that differ only in the opponent and goalkeeper or only
      in the game state, are not mutually singular. (c) Team, opponent, and goalkeeper effects each
      sum to zero. In play, chances from one spot differ in their creation, and a match can pass the
      75th minute or change score against the same goalkeeper.
(A5) Exposure and frailty. The minutes Tr are observed, every pattern probability πw is positive,
      and 0 < ϱ < ∞, so that every combination of the two meta-attributes occurs.
(A6) Marks. The mark distributions Mrb do not depend on the attributes or the frailty, so that a
      shot’s exact spot and creation say nothing about the player’s type beyond its bin and row.
   Of these, (A6) and the positive deep-layer loadings in (A1) are substantive, and the others hold
by construction or can be checked in the data (Section B.1). Under them, Theorem 1, proved in
Section B.7, establishes identifiability without label switching.


                                                    15
Theorem 1 (Identifiability of the SDCDM). Assume (A1)–(A6). Suppose the law of the shots,
marks, and outcomes is observed for players of every position and foot, every position includes
players with a known preferred foot, every two teams field players of a common position and foot,
every game state is observed for a player who also plays the reference state for the same team, and
chains of rows that differ only in the opponent and goalkeeper connect any two opponent–goalkeeper
pairs that face shots. Given each player’s position, foot, and rows, this law determines the following,
with no attribute or pattern relabeled:
   (i) the frailty shape ϱ, the pattern probabilities πw , and the deep-layer parameters ηk0 and ηk1 ;
  (ii) the style lifts τk and the attribute-free count intensities, with the team, game-state, position,
       and side effects and the mode baselines;
 (iii) the finishing lifts βz , the covariate coefficients γ, the mode offsets εu,z , and the conversion
       log-odds of every shot;
  (iv) the location function B(s) = α0 + d(s)⊤ ϑ0 + Z0 (s) on the support of the shot locations, and
       the sums δo + κh for the opponent–goalkeeper pairs that face shots, up to one common constant.
       When the graph that links each opponent to the goalkeepers facing shots for it is connected,
       the sum-to-zero constraints fix the constant and separate δ from κ.

    With enough players, Theorem 1 rules out hidden trade-offs, separating shooting volume from
the profile and each finishing attribute’s prevalence from its lift, while the positive lifts and loadings
fix every label. Only the split between team defense and goalkeeping, left to the prior as most
teams field one goalkeeper, and the location function B away from the shots remain open, without
affecting any quantity reported in Section 6 (Section B.5).

4.2   Ignoring informative shot selection
Unlike the SDCDM, conventional analyses condition on the shots a player took. A conversion-only
model keeps only the conversion layer and treats the shots as fixed, so a player with n shots and
outcomes Y has likelihood
                                                      n
                                                                                   }︁1−Ym
                        L̃(Y) =                            θ̃m (F)Ym 1 − θ̃m (F)                     (12)
                                    ∑︂               ∏︂             {︁
                                             p̃(F)                                          ,
                                  F∈{0,1}3           m=1


where θ̃m has the form (5) and the weights p̃(F) are shared by all players, whatever their shots.
Under the SDCDM and (A6), the outcomes given the shots follow the same form with weights
Pr(F | N) that depend on the shot counts N. For a footed shot from zone z with goal probabilities
θ(0) < θ(1) without and with Fz , and Wz (N) = Pr(Fz = 1 | N),

                            Pr(Y = 1 | υ, N) = θ(0) + Wz (N) θ(1) − θ(0) .                           (13)
                                                                         (︁         )︁


The finishing gap has the weight Wz (N), which a conversion-only model fixes across players.
Proposition 2, proved in Section B.8, shows that a likelihood conditional on observed shots can
be misspecified when selection and response attributes (style and finishing) share meta-attributes,
which can lead to inconsistent estimates of the prevalence and response parameters.

Proposition 2 (Ignoring informative shot selection). Assume (A1), (A2), (A5), and (A6), and let
the finishing attribute Fz share its parent with a style attribute Sk .



                                                          16
     (i) The conversion-only likelihood, which conditions on the observed shots, is misspecified: for
         every row and every footed bin of zone z, Wz (N) is not constant over the shot counts N with
         at least one shot in that row and bin, so no law of the form (12) is the law of the outcomes
         given the shots.
    (ii) Its estimates can be inconsistent: in a two-class version of the model with one row and one
         strong-foot bin, the conversion-only estimator of the finishing prevalence, baseline, and lift, on
         a compact parameter set with the truth in its interior, converges to values other than the truth,
         and so does its posterior when that limit is unique and the model is locally asymptotically
         normal there.
    Part (i) applies to every zone, since each finishing attribute shares its parent with its zone’s
shooting attribute. Under positive loadings, frequent shooters from a zone more often hold its
finishing attribute and take a disproportionate share of the shots, so a conversion-only fit reflects the
share of finishers among them rather than in the population. In the two-class model of Section B.8,
with parameters close to the fitted ones, its limit overstates the prevalence (Figure B.1), a bias that
more players do not remove, whereas modeling the shot generation process removes it under (A6).
Identity (13) also shows why one season says little about the prevalence under any model, since for
shots of given difficulty the goal rate depends on the prevalence and the lift almost entirely through
their product. Section 5 examines these results over one season, in which shot counts sharpen the
classification of finishers while every model’s prevalence estimate stays near its prior.


5      Simulation studies
Theorem 1 and Proposition 2 hold as the number of players grows, whereas a league season gives
most players a few dozen shots. In this section, we provide an overview of simulation studies of
the Spatial Deep Cognitive Diagnostic Model (SDCDM) at this scale, with all five studies in full in
Section D and Figure D.1 of the Appendix.
    The studies reuse the match schedules, minutes, positions, and game-state exposures of 2015/16,
so that shots are as sparse as in real play. Simulation 1 fits 50 replicates of the four-league design at
each of three finishing lifts, β = 0.15, 0.27, and 0.50, against a Bayes ceiling, the posterior at the
true parameters. Simulation 2, on the Premier League design at β = 0.27, crosses the deep loading
of finishing on its parent (0, 1, or 2, where 0 makes finishing unrelated to style) with the style-lift
scale τ ∈ {0.35, 0.7}. Each comparator drops one part of the SDCDM. The conversion-only model
(12) drops the shot counts, the shared-attribute model gives each zone’s finishing lift to its style
attribute, and logistic expected goals (logistic xG) score players by their standardized goals above
expectation.
    Based on these results, we draw three conclusions. (1) The SDCDM recovers what one season
can reveal, classifying every attribute almost as well as the Bayes ceiling, although for finishing
that ceiling is itself only about 0.62, because a few dozen shots per player leave finishers and
non-finishers overlapping. (2) Shot choices improve the classification of finishers once style and
finishing are linked. When finishing is unrelated to style, the SDCDM identifies finishers slightly
less well than the conversion-only model, because it estimates deep-layer parameters that carry no
information there. Once finishing shares a parent with style, the SDCDM pulls ahead, and its lead
grows steadily with the strength of that link and with how distinct shooting styles are, reaching
an AUC of 0.607 against 0.532 at the strongest link and τ = 0.7. The conversion-only model and
logistic xG stay flat across the settings, since neither uses shot choices, whereas the shared-attribute

                                                     17
model improves with the link but stays below the SDCDM, because it forces style and finishing
to coincide (Section D.2). This demonstrates that, when shooting style and finishing ability share
common underlying attributes, jointly modeling shooting attempts and their outcomes improves
the estimation of finishing. (3) No model learns the prevalence of finishing from one season. Each
estimate stays near the value its own prior implies, about 0.6 for the SDCDM whatever the truth, so
its error reflects where its prior sits, near the real-data estimates, rather than what the data reveal.
    Across four scenarios that depart from the model’s assumptions but keep shooting style and
finishing positively linked, the SDCDM still classifies finishers best (Simulation 3, Section D.3).
Under a negative association between style and finishing, however, the SDCDM classifies finishers
worse than chance because its positive loadings rule out that relationship. For this reason, we
check the sign of the association on the real data in Section 6.1. Even when the same players are
followed over three seasons, the estimated prevalence of finishing remains near 0.6 (Simulation 5,
Section D.4). The analysis that follows in Section 6 therefore evaluates finishing through player-level
contrasts and shot swaps.


6     Real Data Analysis
We fit the Spatial Deep Cognitive Diagnostic Model (SDCDM) to the 8,658 open-play shots of
the 2021/22 English Premier League. Player-level attribute probabilities are computed from 200
thinned posterior draws, and expected-goals contrasts, decompositions, shot swaps, and case studies
from 1,000, for the 326 regular players with at least 900 minutes played.

6.1   Model fit, ablations, and predictive performance
All four NUTS chains (4,000 draws each after warm-up) satisfy the convergence diagnostics of
Section 3.3, and posterior predictive checks confirm that the fitted model reproduces both the
spatial shot distribution and goal totals. Across all zone–mode combinations, posterior predictive
expected goals remain within 6.6 goals of observed counts, with the largest discrepancy being a
modest over-prediction on wide strong-foot shots (102.6 expected vs. 96 observed). The player-level
shot-count distribution is likewise well calibrated, predicting 52.7 players with zero shots against 55
observed, and all 31 summary statistics of league-wide shot geometry fall within their 90% posterior
predictive intervals (Section E.2).
    Posterior estimates sharply separate shooting style from finishing skill (Figure 3 and Figure E.1;
intervals below are 95% credible intervals). Style lifts are substantial and precisely estimated,
ranging from τ = 0.83 for two-footed shooting to τ = 1.97 [1.80, 2.15] for aerial threat. By contrast,
finishing lifts are smaller and carry considerably greater uncertainty: β = 0.32 [0.02, 0.74] for central
finishing, 0.20 for wide-angle finishing, and 0.53 for long-range finishing. In the deep layer, box
threat loads most strongly on aerial threat (4.43) and perimeter threat on wide-box shooting (4.28),
whereas the loadings on the finishing attributes are weakly identified. Consistent with Sections 4.2
and 5, a single season provides limited information about the population prevalence of finishing skill:
although posterior mean finishing prevalences range from 0.57 to 0.73, the corresponding deep-layer
intercepts retain posterior standard deviations of 0.95 to 1.08, essentially matching their N (0, 1)
prior scale.
    The additional data sets in Table 1 exhibit the same structural separation, with style lifts
spanning 0.85 to 1.70 compared with finishing lifts of 0.16 to 0.49 across the women’s leagues and


                                                   18
Table 3: Out-of-sample predictive comparisons, reported as SDCDM minus comparator (negative differences
favor the SDCDM for log loss and MSE; positive differences favor the SDCDM for log predictive density).
Shot-level log loss: match-grouped five-fold cross-validation against the best logistic expected-goals baseline
(95% match-resampled intervals). Held-out shot counts: log predictive density by cell and mode against the
count model without attributes (±1 standard error). Team-match goals: mean squared error per team-match
against summed logistic expected goals, with the SDCDM’s expected goals also summed over the shots, and
with matchday-resampled 95% intervals or the range across ten fixed hold-out splits (in parentheses).

                                      SDCDM      Comparator      Difference
Shot-level log loss
Premier League 2021/22                  0.2911         0.2916    −0.0006 [−0.0016, +0.0006]
Men’s leagues 2015/16                   0.2504         0.2504    +0.0000 [−0.0007, +0.0007]
Premier League 2015/16                  0.2611         0.2588    +0.0022 [+0.0001, +0.0044]
Women’s leagues 2023/24                 0.2770         0.2765    +0.0005 [−0.0008, +0.0019]
Bundesliga 2023/24                      0.2948         0.2941    +0.0007 [−0.0005, +0.0020]
Held-out shot counts, Premier League 2021/22
Log predictive density            −46,196.5         −46,985.3    +788.9 ± 82.8
Team-match goals, mean squared error
2015/16, leave one matchday out      1.2938            1.3010    −0.0072 [−0.0194, +0.0047]
2015/16, fixed hold-out              1.4216            1.4380    −0.0164 (−0.0271, −0.0103)
2021/22, leave one matchday out      1.3628            1.3660    −0.0032
2021/22, fixed hold-out              1.3588            1.3737    −0.0149 (−0.0180, −0.0091)


Impect’s Bundesliga (Section F). In prior sensitivity checks, varying the priors on the lifts, the
Gaussian-process length-scales, and the gamma frailty changes the posterior profiles of 7% to 15%
of regular players, mainly through wide-angle finishing. These alternatives shift leave-one-player-out
(LOO) predictive fit by no more than roughly one standard error. The prior on the deep-layer
intercepts matters more, and widening it to N (0, 22 ) changes 26% of the profiles, mostly through
wide-angle finishing, as expected when a single season provides little information about finishing
prevalence (Section E.7).
     We compare the SDCDM against restricted and unrestricted alternatives fitted to the 2015/16
men’s leagues (Section E.4). First, the conversion-only model of Proposition 2 recovers finishing
lifts of comparable magnitude (0.22, 0.23, and 0.35) but leaves finishing prevalences anchored
at their prior. Second, collapsing each zone’s style and finishing attributes into a single shared
attribute reduces the central finishing lift from 0.22 to 0.07, as the far more abundant shot counts
dominate estimation and reduce the shared attribute to a shot-location indicator. Third, replacing
the 19-parameter deep layer with a saturated 255-parameter distribution over all 256 profiles yields
similar lifts; moreover, all 15 pairwise log odds ratios between style and finishing attributes have
95% credible intervals covering zero across the 2015/16 men’s leagues, the women’s leagues, and the
Bundesliga, indicating no empirical evidence of the negative style–finishing association explored in
Simulation 3.
     Table 3 evaluates out-of-sample predictive accuracy. At the shot level, the SDCDM matches
the held-out log loss of the best logistic expected-goals model in four of five data sets, trailing
only on the 2015/16 Premier League fitted in isolation (by 0.9%). Proprietary provider models,
which incorporate additional features and training data, achieve the lowest log loss where available
and tie the SDCDM on the 2021/22 Premier League. Figure E.3 further compares the SDCDM


                                                      19
                            Box threat (74)            Mixed (17)                                    Perimeter threat (235)
                                     DEF                                            DEF                          MID        WIDE     AM    FWD

             Box threat
        Perimeter threat
   Central-box shooting
     Wide-box shooting
   Long-range shooting
            Aerial threat
   Two-footed shooting
      Central finishing
   Wide-angle finishing
   Long-range finishing
                         Rüdiger
                         Laporte

                                    Van Dijk
                                     Gabriel

                                                Maguire
                                                 Souček
                                                Benteke
                                                Welbeck
                                                    Son
                                               Ødegaard
                                                   Jota
                                                                 Cucurella
                                                                             Alexander-Arnold
                                                                                Reece James
                                                                                     Cancelo




                                                                                                   De Bruyne
                                                                                                    Gallagher
                                                                                                Bernardo Silva
                                                                                                                             Rodri
                                                                                                                    Ward-Prowse
                                                                                                                          McGinn
                                                                                                                            Neves
                                                                                                                            Xhaka
                                                                                                                              Rice
                                                                                                                           Gordon
                                                                                                                    Saint-Maximin
                                                                                                                             Salah
                                                                                                                             Saka
                                                                                                                            Ziyech
                                                                                                                        Raphinha
                                                                                                                 Bruno Fernandes
                                                                                                                    Gabriel Jesus
                                                                                                                             Vardy
                                                                                                                          Ronaldo
                                                                                                                             Kane
 Posterior probability             Clubs:      Man. City      Liverpool        Chelsea       Tottenham                    Arsenal    Man. United
                                               West Ham        Leicester        Brighton      Wolves                    Newcastle
0        0.5           1
 Shade of the attribute's hue                  Crystal Palace       Aston Villa        Southampton                     Everton    Leeds


Figure 4: Latent player profiles in the 2021/22 Premier League. Each column corresponds to one of the 326
regular players (≥ 900 minutes), and each row to an attribute, shaded in the attribute’s hue by its posterior
inclusion probability (gray for the meta-attributes). Players are grouped by their modal meta-attribute (74
box threats, 17 mixed players with both meta-attribute probabilities at most 0.5, and 235 perimeter threats)
and then by position; named players are indicated below their columns with club-coded markers. Of the 74
box threats, 58 are defenders and 70 hold aerial threat. Style attributes separate players sharply, whereas all
finishing probabilities lie between 0.38 and 0.94, reflecting weak single-season separation of finishing skill.


with two Bayesian conversion-only models, including a spatial item-response analogue of Das and
Mondal (2026). Unlike conversion-only benchmarks, the SDCDM jointly predicts shot locations and
rates, where the style attributes improve held-out log predictive density by 789 ± 83 (Section E.3).
For team-match goal totals in Table 3, the SDCDM’s player-adjusted expected goals are summed
over the shots in both seasons, as logistic expected goals are. Evaluated on this common basis,
the SDCDM yields lower mean squared error than summed logistic expected goals under every
validation scheme in 2015/16 and in all ten fixed hold-out splits in 2021/22. When one matchday is
left out at a time, however, the matchday-resampled 95% interval for the difference includes zero in
2015/16, and the difference in the smaller single 2021/22 season stays within sampling variability.
Overall, the SDCDM achieves competitive shot-level calibration and modest gains in team-level
goal prediction while jointly estimating interpretable latent profiles of shot selection.

6.2      Substantive findings: what shot choices reveal
We now address the three substantive questions posed in Section 2.2.

Q1. Player types and temporal persistence. Among the 326 regular players in Figure 4, a
majority have posterior probability exceeding 0.5 of holding central-box shooting (262) or wide-box


                                                                              20
shooting (210), whereas fewer hold long-range shooting (131), aerial threat (71), or two-footed
shooting (65). The 74 box threats consist predominantly of center-backs who attack set pieces
aerially (e.g., Van Dijk, Rüdiger, Maguire), alongside a small number of target forwards (e.g.,
Benteke). The 235 perimeter threats span shooting full-backs (Alexander-Arnold, Cancelo), central
midfielders (Ward-Prowse), and high-volume forwards (Kane, Ronaldo, Vardy). Son exhibits a
distinct mixed profile, holding central-box and two-footed shooting with posterior probability 1.00
but neither meta-attribute.
    These latent style profiles persist across seasons (Figure 1). Across the 736 male players with
at least five shots and ten matches in both 2015/16 and 2017/18, posterior probabilities for box
threat and perimeter threat exhibit inter-season correlations of 0.76 and 0.75, approaching the
persistence of expected goals per 90 minutes (0.79). By contrast, central finishing correlates at only
0.14—comparable to raw goals above expectation (0.19)—while the higher correlations for wide-angle
(0.70) and long-range (0.71) finishing arise primarily through their shared parent, perimeter threat.
The persistence gap between shot generation and conversion documented by McHale and Szczepański
(2014) thus extends to spatial and modal shot selection even after adjusting for position and team
strength. Profiles also replicate across data providers: for the 15 Bayer Leverkusen players with
at least 900 minutes in separate fits to StatsBomb and Impect event data, meta-attribute and
style posterior probabilities correlate at 0.73 to 0.97 (Section A.5). Furthermore, the profiles carry
forward-looking predictive value: fitted to 2015/16, the SDCDM improves 2017/18 out-of-sample
log predictive density over a population baseline by 0.38 nats per player across 1,329 linked players,
and with club effects carried forward it ranks the 699 regular players’ next-season goals per 90
minutes more accurately than carrying forward 2015/16 scoring rates (Spearman correlation 0.717
vs. 0.646; Table F.1). Taken together, these results indicate that a player’s spatial shot profile is a
stable, reproducible trait.

Q2. Marginal contribution of finishing skill. We next quantify the marginal effect of the
finishing attributes on expected goals per 90 minutes. Switching on a finishing attribute produces
a small expected gain: +0.013 [0.001, 0.032] goals per 90 minutes for central finishing, +0.007 for
long-range finishing, and +0.003 for wide-angle finishing, compared with +0.062 for central-box
shooting and +0.074 for aerial threat (Figure E.5). Nevertheless, the finishing terms appropriately
rank the season’s largest over-performers at the top: Son (22 goals from 13.9 Wyscout expected
goals) ranks first at +0.015 [+0.000, +0.059] per 90 minutes, ahead of De Bruyne (15 from 4.9
expected) and Vardy (15 from 8.7), whereas Kane (13 goals from 16.0 expected) ranks 319th.
    To isolate finishing from shot selection on realized chances, Table 4 reports counterfactual condi-
tional shot swaps, evaluating player A’s observed shots (holding location, mode, covariates, opponent,
and goalkeeper fixed) under player B’s posterior finishing distribution. Applying Kane’s finishing to
Son’s 80 shots lowers expected goals from 12.96 to 11.77, a difference of −1.19 [−4.37, +0.01] goals
over the season. Every other pair in Table 4—as well as analogous swaps among Messi, Ronaldo,
Suárez, and Vardy in 2015/16 (Section E.5)—shifts season totals by less than one goal. Thus, Son’s
estimated finishing advantage over Kane accounts for roughly one goal over a full season, with most
of the discrepancy between his 22 observed goals and 12.96 model goals attributable to single-season
binomial variation.
    This strong shrinkage is driven by the inherent sampling noise of a few dozen Bernoulli trials
rather than by the binary discretization of Fi . Among the 23 Women’s Super League players in
2023/24 with at least 30 footed shots, the empirical spread of raw conversion above expectation is


                                                  21
Table 4: Counterfactual conditional shot swaps in the 2021/22 Premier League: posterior mean model goals
on player A’s realized shots under player A’s versus player B’s finishing posterior, with the difference (B −
A) and its 95% credible interval from 1,000 posterior draws.

                                                     Model goals
A’s shots   B’s finishing Shots A’s goals A’s finishing B’s finishing            B−A
Son         Kane              80         22         12.96          11.77   −1.19 [−4.37, +0.01]
Kane        Son              116         13         13.87          14.78   +0.91 [−0.06, +3.45]
Son         Salah             80         22         12.96          12.22   −0.74 [−3.47, +0.01]
Salah       Son              122         18         18.22          19.03   +0.81 [−0.15, +4.01]
Kane        Ronaldo          116         13         13.87          14.14   +0.27 [−0.08, +0.92]
De Bruyne   Salah             65         15          5.91           5.62   −0.29 [−1.09, −0.02]


0.55 on the log-odds scale, compared with 0.015 for the SDCDM finishing estimates and 0.039 for
a continuous-ability counterpart. A residualized goals-above-expectation test (Bajons and Kook,
2026) corroborates this conclusion: no player in the 2021/22 Premier League achieves statistical
significance after Benjamini–Hochberg false discovery rate control (Benjamini and Hochberg, 1995).
Consequently, a single season of goals above expectation provides weak evidence of true finishing
skill.

Q3. Decomposition into team context, creation, and finishing. To disentangle club
strength from individual shot selection and conversion, we decompose each player’s model-implied
expected goals per 90 minutes against two counterfactual reference players. Both references match
the player’s position, game-state exposure, and minutes while holding the population attribute
distribution, but one plays for a league-average team and the other for the player’s actual club. The
difference between these two references defines team context; the remaining gap between the player
and the same-club reference is partitioned via symmetric Kitagawa–Oaxaca weights (Kitagawa,
1955; Oaxaca, 1973) into creation (attributable to shot selection Si ) and finishing (attributable to
conversion Fi ).
    Across the six leading attackers in Figure 5, 2021/22 output differences are governed almost
entirely by team context and creation. Although Son outscored Kane by 22 open-play goals to 13,
Kane ranks higher in expected goals per 90 minutes (0.336, 8th) than Son (0.307, 15th). Sharing
nearly identical team context as teammates, Kane’s advantage stems from creation (including the
higher positional baseline of a central forward), only partially offset by Son’s finishing (Table E.1).
Salah leads Son by +0.111 [+0.043, +0.147] expected goals per 90 minutes, nearly all attributable to
Liverpool’s stronger team context, whereas Ronaldo’s 0.426 (2nd in the league) combines a near-zero
team context at Manchester United with the league’s highest creation term. Game state has a
comparatively modest effect: trailing by one goal late in a match adds +0.011 [−0.012, +0.034]
expected goals per 90 minutes through elevated shot volume (Figure E.5). Separating team context
from individual shot creation is therefore central to player evaluation and recruitment.

6.3    Longitudinal case studies
To illustrate these mechanisms at the individual level, Figure 5 tracks six prominent attackers—
Cristiano Ronaldo, Mohamed Salah, Harry Kane, Heung-Min Son, Kevin De Bruyne, and Jamie


                                                     22
                                                       Central-box shooting

                                                       Long-range shooting

                                                       Two-footed shooting


                                                                              Long-range finishing
                                                                              Wide-angle finishing
                                                       Wide-box shooting
                                    Perimeter threat




                                                                              Central finishing
                                                       Aerial threat
                                    Box threat                                                             Expected           Team
                                                                                                            goals            context           Creation         Finishing
       Cristiano Ronaldo
       2015/16   Real Madrid WIDE
       2017/18   Real Madrid FWD
       2021/22   Man. United FWD

       Mohamed Salah
       2015/16   Roma        WIDE
       2017/18   Liverpool   FWD
       2021/22   Liverpool   WIDE

       Harry Kane
       2015/16   Tottenham   FWD
       2017/18   Tottenham   FWD
       2021/22   Tottenham   FWD

       Heung-Min Son
       2015/16   Tottenham   WIDE
       2017/18   Tottenham   WIDE
       2021/22   Tottenham   WIDE

       Kevin De Bruyne
       2015/16   Man. City   WIDE
       2017/18   Man. City     AM
       2021/22   Man. City    MID

       Jamie Vardy
       2015/16   Leicester   FWD
       2017/18   Leicester   FWD
       2021/22   Leicester   FWD

                                                                                                     0.0     0.4     0.8    0.0     0.4       0.0     0.4       0.0       0.4
                                                                                                                                  Expected goals per 90 minutes
                                                                                                           Reference player: same position, average attributes and team
                                                                                                           Player (club marker)        Posterior mean, 95% interval
                                    0            0.5             1
                                        Posterior probability
                                    (shade of the attribute's hue)


Figure 5: Longitudinal profiles for six players across three independent model fits: StatsBomb 2015/16
men’s leagues, Wyscout 2017/18 men’s leagues, and Wyscout 2021/22 Premier League. Each row corresponds
to a player-season, annotated with club and provider-recorded position. Left: posterior inclusion probabilities
for each attribute. Right: posterior mean expected goals per 90 minutes (filled club marker with 95% credible
interval) relative to a league-average-team reference player (open diamond) matched on position, game state,
and minutes, together with the Kitagawa–Oaxaca decomposition into team context, creation, and finishing.
Because fits differ in provider, league population, and position definitions, totals and binary profiles compare
more directly across seasons than individual decomposition terms. Across all trajectories, creation and team
context dominate finishing.




                                                                                                       23
Vardy—across all three fits (each with at least 900 minutes per season).
     Ronaldo takes the most shots of the six in 2015/16 and 2017/18, at 5.26 and 5.70 per 90 minutes,
shifting his shooting closer to goal between those two seasons as attempts from outside the box
fall from 1.58 to 0.79 per 90 minutes while central-box attempts rise. In 2021/22, he shoots less
overall, at 3.27 shots per 90 minutes, with 0.48 from outside the box. In 2017/18, he reaches 0.849
[0.809, 0.893] expected goals per 90 minutes—the highest among regular players across the five
leagues—driven predominantly by creation. Salah’s transition from a wide role at Roma to the focal
point of Liverpool’s attack reflects gains in both team context and creation: he rises from 170th
among regular players at Roma (0.220) to 6th across the five leagues in 2017/18 (0.541), when he
scored 31 open-play goals. His finishing contribution that season, +0.029 [+0.005, +0.065], is the
largest across all 18 player-seasons yet remains small relative to his creation term.
     Kane and Son, teammates at Tottenham Hotspur across all three seasons, follow distinct
trajectories. Kane retains long-range shooting throughout and peaks in 2017/18 through creation
(2nd across the five leagues at 0.597). Son progresses from a rotational wide player (1,258 minutes
in 2015/16) to Tottenham’s primary scorer, retaining two-footed shooting across all three fits as
his creation climbs. For De Bruyne and Vardy, positional classification and club strength strongly
influence the decomposition: De Bruyne’s creation term is negative when recorded as a wide player
and later as an attacking midfielder, partly reflecting shifts in the positional baseline, while Vardy
concentrates his attempts inside the penalty area as Leicester’s team context turns negative.
     Across all 18 player-seasons, finishing contributions span a narrow range from −0.005 to
+0.029 expected goals per 90 minutes, whereas creation spans −0.084 to +0.462. Career output
therefore varies primarily through changes in shot creation and team context rather than conversion.
Meanwhile, core style attributes persist across all three independent fits, such as long-range shooting
for Kane and two-footed shooting for Ronaldo and Son, which reinforces the conclusions of Q1.
     These trajectories point to four concrete lessons for scouting, coaching, and contract valuation:
1. Discount single-season finishing surges when projecting future goals. Even in historically prolific
    conversion seasons, such as Salah’s 2017/18 (31 open-play goals, +0.029 finishing) or Son’s 2021/22
   (22 goals, +0.015), estimated finishing skill accounts for only a small fraction of total expected
    output. Paying a transfer or wage premium for one season of high goals above expectation risks
    overpaying for binomial noise.
2. Separate portable creation from club-specific team context. Comparing Salah’s move from Roma
    to Liverpool with Ronaldo’s 2021/22 season at Manchester United illustrates why raw expected
    goals can mislead recruitment. A player whose output is buoyed by a dominant club’s team
    context may regress upon moving to a weaker side, whereas a player generating a large creation
    term in a neutral or negative team context (such as Ronaldo at Manchester United or Vardy as
    Leicester declined) demonstrates individual chance-getting that is more likely to translate across
    environments.
3. Match persistent style profiles to tactical roles. Because style attributes such as two-footedness
   (Son, Ronaldo) and long-range shooting (Kane) remain stable across seasons and data providers,
    they offer a reliable basis for evaluating tactical fit—for example, identifying forwards who
    can threaten from both sides of the box versus midfielders who stretch compact defenses from
    distance.
4. Account for role and age-related spatial adaptation. Ronaldo’s steady reduction in long-range
    volume (1.58 to 0.48 per 90 minutes) and Vardy’s concentration inside the penalty area show
    that aging attackers can sustain high-value output by moving their shots away from long range


                                                  24
    and into the penalty area. Conversely, De Bruyne’s negative creation term highlights a practical
    caveat for analysts: because creation is measured relative to a positional baseline, evaluating
    hybrid or playmaking players requires reading their spatial profile alongside their recorded tactical
    role.


7     Discussion
In this paper, we have developed a Spatial Deep Cognitive Diagnostic Model (SDCDM) for jointly
characterizing shooting style and finishing ability in soccer. Unlike conventional expected goals
models that condition on observed shooting attempts, the SDCDM explicitly accounts for informative
shot selection and captures dependence between shooting style and finishing attributes through
shared latent meta-attributes. We have established theoretical results concerning model identifiability
and the consequences of ignoring informative item selection, and developed an efficient posterior
computation procedure through exact likelihood factorization. Our analyses of professional soccer
data across multiple competitions, seasons, and data providers demonstrate that the proposed
framework identifies interpretable and reproducible player attributes while improving the prediction
of future scoring performance. More importantly, our decomposition of expected scoring contributions
reveals that team context and individual chance creation account for substantially more variation
among leading attackers than finishing ability alone. These findings provide new insights into
individual scoring performance and suggest that player evaluation and recruitment may benefit
from greater emphasis on persistent shooting characteristics rather than conventional measures of
finishing performance. From a broader statistical perspective, the SDCDM provides a framework for
latent attribute learning in settings where both the observation mechanism and response behavior
depend on underlying individual attributes.
    Despite these contributions, the proposed framework has several limitations. First, the SDCDM
relies on a prespecified structure of discrete latent attributes and their relationships with higher
level meta-attributes. Although this formulation facilitates interpretability and establishes a
foundation for identifiability, it may not fully capture the complexity and heterogeneity of individual
shooting abilities. Second, the current framework characterizes player attributes within individual
seasons without explicitly modeling their temporal evolution. Changes in player abilities associated
with aging, injuries, tactical adjustments, and transfers between teams are therefore not directly
accommodated. Third, although the proposed model accounts for important contextual factors,
observed shooting attempts reflect both individual decisions and the opportunities available to
players. Without detailed information on player movements, defensive pressure, and alternative
actions preceding a shot, it remains challenging to fully distinguish individual shooting preferences
from opportunity availability. Consequently, the proposed decomposition should be interpreted as a
model-based characterization of scoring contributions rather than a causal attribution of individual
and team effects.
    These limitations motivate several directions for future research. From a methodological
perspective, an important extension is to develop more flexible deep cognitive diagnostic models that
allow the number and dependence structure of latent attributes to be learned from the data while
preserving interpretability and identifiability. Incorporating dynamic latent attribute structures
would further enable the characterization of individual skill development, temporal changes in
shooting profiles, and adaptation to different team environments. Another promising direction
is to integrate informative item selection with causal inference to better distinguish individual


                                                   25
decision making from contextual influences. From an application perspective, integrating high-
resolution tracking data with event data would allow more comprehensive characterization of
available shooting opportunities, defensive configurations, and interactions among players. Such
developments could facilitate the evaluation of player compatibility with different tactical systems,
the prediction of performance following transfers, and the identification of individual development
needs. Beyond soccer, extending the SDCDM to other sports and scientific applications in which
individuals selectively generate observations according to their underlying attributes represents
another promising direction for statistical research.


Data and code availability
The event data of the 2021/22 Premier League and of Euro 2020 were provided by Hudl Wyscout under
an agreement that allows their analysis and the publication of results but not their redistribution.
The other event data are public releases by StatsBomb (StatsBomb, 2026), by Wyscout for the
2017/18 season and the 2018 World Cup (Pappalardo et al., 2019b) and by Impect (Impect, 2026).
The code for data processing, model fitting and analysis is released with the paper, together with
the derived results.


References
Elizabeth S. Allman, Catherine Matias, and John A. Rhodes. Identifiability of parameters in latent
  structure models with many observed variables. The Annals of Statistics, 37(6A):3099–3132, 2009.
  doi: 10.1214/09-AOS689.

Robert Bajons and Lucas Kook. Rethinking player evaluation in sports: Goals above expectation
  and beyond. arXiv:2509.20083v2, 2026.

Yoav Benjamini and Yosef Hochberg. Controlling the false discovery rate: A practical and powerful
  approach to multiple testing. Journal of the Royal Statistical Society Series B: Statistical
  Methodology, 57(1):289–300, 1995. doi: 10.1111/j.2517-6161.1995.tb02031.x.

Tianqi Chen and Carlos Guestrin. XGBoost: A scalable tree boosting system. In Proceedings of the
  22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining, pages
  785–794, New York, NY, USA, 2016. ACM. doi: 10.1145/2939672.2939785.

Steven Andrew Culpepper and James Joseph Balamuta. A hierarchical model for accuracy and choice
  on standardized tests. Psychometrika, 82(3):820–845, 2017. doi: 10.1007/s11336-015-9484-7.

Sayan Das and Debashis Mondal. A spatial hierarchical item response theory for soccer shot
  outcomes. arXiv:2612.00732v1, 2026.

Jesse Davis and Pieter Robberechts. Biases in expected goals models confound finishing ability.
  arXiv:2401.09940v2, 2026.

dcaribou. transfermarkt-datasets: Extract, prepare and publish Transfermarkt datasets. https:
  //github.com/dcaribou/transfermarkt-datasets, 2026. Released under CC0 1.0. Accessed
  December 2026.


                                                 26
Tom Decroos, Lotte Bransen, Jan Van Haaren, and Jesse Davis. Actions speak louder than
  goals: Valuing player actions in soccer. In Proceedings of the 25th ACM SIGKDD International
 Conference on Knowledge Discovery & Data Mining, pages 1851–1861. ACM, 2019. doi: 10.1145/
  3292500.3330758.

Peter J. Diggle, Raquel Menezes, and Ting-Li Su. Geostatistical inference under preferential
  sampling. Journal of the Royal Statistical Society Series C: Applied Statistics, 59(2):191–232,
  2010. doi: 10.1111/j.1467-9876.2009.00701.x.

Javier Fernández, Luke Bornn, and Daniel Cervone. A framework for the fine-grained evaluation
  of the instantaneous expected value of soccer possessions. Machine Learning, 110(6):1389–1427,
  2021. doi: 10.1007/s10994-021-05989-6.

Alexander Franks, Andrew Miller, Luke Bornn, and Kirk Goldsberry. Characterizing the spatial
  structure of defensive skill in professional basketball. The Annals of Applied Statistics, 9(1):
  94–121, 2015. doi: 10.1214/14-AOAS799.

Will Frost, Ryan Groom, and Scott B. Nicholls. The use of performance analysis and data driven
 approaches within senior men’s football recruitment. International Journal of Sports Science &
 Coaching, 20(2):604–616, 2025. doi: 10.1177/17479541251315948.

Nicholas Grieshop, Yong Feng, Guanyu Hu, and Michael Schweinberger. A continuous-time stochastic
  process for high-resolution network data in sports. Statistica Sinica, 35:1899–1916, 2025. doi:
  10.5705/ss.202023.0050.

Yuqi Gu. Going deep in diagnostic modeling: Deep cognitive diagnostic models (DeepCDMs).
 Psychometrika, 89(1):118–150, 2024. doi: 10.1007/s11336-023-09941-6.

Yuqi Gu and Gongjun Xu. The sufficient and necessary condition for the identifiability and estima-
  bility of the DINA model. Psychometrika, 84(2):468–483, 2019. doi: 10.1007/s11336-018-9619-8.

Yuqi Gu and Gongjun Xu. Partial identifiability of restricted latent class models. The Annals of
 Statistics, 48(4):2082–2107, 2020. doi: 10.1214/19-AOS1878.

Matthew D. Hoffman and Andrew Gelman. The No-U-Turn sampler: Adaptively setting path
 lengths in Hamiltonian Monte Carlo. Journal of Machine Learning Research, 15(47):1593–1623,
 2014. URL https://jmlr.org/papers/v15/hoffman14a.html.

Guanyu Hu, Hou-Cheng Yang, and Yishu Xue. Bayesian group learning for shot selection of
 professional basketball players. Stat, 10(1):e324, 2021. doi: 10.1002/sta4.324.

Impect. IMPECT open data. https://github.com/ImpectAPI/open-data, 2026. Bundesliga
  2023/24 event data. Accessed December 2026.

Jieying Jiao, Guanyu Hu, and Jun Yan. A Bayesian marked spatial point processes model for
  basketball shot chart. Journal of Quantitative Analysis in Sports, 17(2):77–90, 2021. doi:
  10.1515/jqas-2019-0106.

Evelyn M. Kitagawa. Components of a difference between two rates. Journal of the American
 Statistical Association, 50(272):1168–1194, 1955. doi: 10.1080/01621459.1955.10501299.

                                               27
B. J. K. Kleijn and A. W. van der Vaart. The Bernstein–von Mises theorem under misspecification.
  Electronic Journal of Statistics, 6:354–381, 2012. doi: 10.1214/12-EJS675.

Stephanie A. Kovalchik. Player tracking data in sports. Annual Review of Statistics and Its
  Application, 10:677–697, 2023. doi: 10.1146/annurev-statistics-033021-110117.

Joseph B. Kruskal. Three-way arrays: Rank and uniqueness of trilinear decompositions, with
  application to arithmetic complexity and statistics. Linear Algebra and its Applications, 18(2):
  95–138, 1977. doi: 10.1016/0024-3795(77)90069-6.

Günter Last and Mathew Penrose. Lectures on the Poisson Process. Institute of Mathematical
 Statistics Textbooks. Cambridge University Press, Cambridge, 2017. doi: 10.1017/9781316104477.

Seunghyun Lee and Yuqi Gu. New paradigm of identifiable general-response cognitive di-
  agnostic models: Beyond categorical data. Psychometrika, 89(4):1304–1336, 2024. doi:
  10.1007/s11336-024-09983-4.

Chen-Wei Liu and Wen-Chung Wang. Non-ignorable missingness item response theory models
 for choice effects in examinee-selected items. British Journal of Mathematical and Statistical
 Psychology, 70(3):499–524, 2017. doi: 10.1111/bmsp.12097.

Patrick Lucey, Alina Bialkowski, Mathew Monfort, Peter Carr, and Iain Matthews. Quality vs
  quantity: Improved shot prediction in soccer using strategic features from spatiotemporal data.
  In Proceedings of the 9th Annual MIT Sloan Sports Analytics Conference, Boston, Massachusetts,
  2015.

Mikayil Mahmudlu, Oktay Karakuş, Hasan Arkadaş, and Can Eyüpoğlu. What if they took the
 shot? a hierarchical Bayesian framework for counterfactual expected goals. arXiv:2511.23072v2,
 2026.

Ian G. McHale and Samuel D. Relton. Identifying key players in soccer teams using network
  analysis and pass difficulty. European Journal of Operational Research, 268(1):339–347, 2018. doi:
  10.1016/j.ejor.2018.01.018.

Ian G. McHale and Łukasz Szczepański. A mixed effects model for identifying goal scoring ability of
  footballers. Journal of the Royal Statistical Society Series A: Statistics in Society, 177(2):397–417,
  2014. doi: 10.1111/rssa.12015.

Andrew Miller, Luke Bornn, Ryan Adams, and Kirk Goldsberry. Factorized point process intensities:
 A spatial analysis of professional basketball. In Proceedings of the 31st International Conference
 on Machine Learning, volume 32 of Proceedings of Machine Learning Research, pages 235–243.
 PMLR, 2014. URL https://proceedings.mlr.press/v32/miller14.html.

Ronald Oaxaca. Male-female wage differentials in urban labor markets. International Economic
 Review, 14(3):693–709, 1973. doi: 10.2307/2525981.

Giovanni Pantuso. The football team composition problem: A stochastic programming approach.
 Journal of Quantitative Analysis in Sports, 13(3):113–129, 2017. doi: 10.1515/jqas-2017-0030.




                                                  28
Luca Pappalardo, Paolo Cintia, Paolo Ferragina, Emanuele Massucco, Dino Pedreschi, and Fosca
  Giannotti. PlayeRank: Data-driven performance evaluation and player ranking in soccer via a
  machine learning approach. ACM Transactions on Intelligent Systems and Technology, 10(5):59,
  2019a. doi: 10.1145/3343172.
Luca Pappalardo, Paolo Cintia, Alessio Rossi, Emanuele Massucco, Paolo Ferragina, Dino Pedreschi,
  and Fosca Giannotti. A public data set of spatio-temporal match events in soccer competitions.
  Scientific Data, 6:236, 2019b. doi: 10.1038/s41597-019-0247-7.
Carolina Silva Pena, Marcelo Azevedo Costa, and Rivert Paulo Braga Oliveira. A new item response
  theory model to adjust data allowing examinee choice. PLOS ONE, 13(2):e0191600, 2018. doi:
 10.1371/journal.pone.0191600.
Du Phan, Neeraj Pradhan, and Martin Jankowiak. Composable effects for flexible and acceler-
 ated probabilistic programming in NumPyro. arXiv:1912.11554, 2019. NeurIPS 2019 Program
 Transformations for Machine Learning Workshop.
Jonathan Pipping-Gamón, Tianshu Feng, and R. Paul Sabin. Beyond expected goals: A probabilistic
  framework for shot occurrences in soccer. arXiv:2512.00203, 2025.
Kai Qi, Guanyu Hu, and Wei Wu. Are made and missed different? an analysis of field goal attempts
 of professional basketball players via depth based testing procedure. The Annals of Applied
 Statistics, 18(3):2615–2634, 2024. doi: 10.1214/24-AOAS1899.
Gabriel Riutort-Mayol, Paul-Christian Bürkner, Michael R. Andersen, Arno Solin, and Aki Vehtari.
 Practical Hilbert space approximate Bayesian Gaussian processes for probabilistic programming.
 Statistics and Computing, 33(1):17, 2023. doi: 10.1007/s11222-022-10167-2.
Pieter Robberechts and Jesse Davis. How data availability affects the ability to learn good xG models.
  In Machine Learning and Data Mining for Sports Analytics, volume 1324 of Communications in
  Computer and Information Science, pages 17–27. Springer, 2020. doi: 10.1007/978-3-030-64912-8_
  2.
Nathan Sandholtz and Luke Bornn. Markov decision processes with dynamic transition probabilities:
 An analysis of shooting strategies in basketball. The Annals of Applied Statistics, 14(3):1122–1145,
 2020. doi: 10.1214/20-AOAS1348.
Hugo Sarmento, M. Teresa Anguera, Antonino Pereira, and Duarte Araújo. Talent identification
 and development in male football: A systematic review. Sports Medicine, 48(4):907–931, 2018.
 doi: 10.1007/s40279-017-0851-7.
Alexander Scholtes and Oktay Karakuş. Bayes-xG: player and position correction on expected goals
  (xG) using Bayesian hierarchical approach. Frontiers in Sports and Active Living, 6:1348983, 2024.
  doi: 10.3389/fspor.2024.1348983.
Arno Solin and Simo Särkkä. Hilbert space methods for reduced-rank Gaussian process regression.
  Statistics and Computing, 30(2):419–446, 2020. doi: 10.1007/s11222-019-09886-w.
Aude Sportisse, Matthieu Marbac, Fabien Laporte, Gilles Celeux, Claire Boyer, Julie Josse, and
 Christophe Biernacki. Model-based clustering with missing not at random data. Statistics and
 Computing, 34(4):135, 2024. doi: 10.1007/s11222-024-10444-2.

                                                 29
StatsBomb. StatsBomb open data. https://github.com/statsbomb/open-data, 2026. Accessed
  November 2026.

Łukasz Szczepański and Ian McHale. Beyond completion rate: Evaluating the passing ability of
  footballers. Journal of the Royal Statistical Society Series A: Statistics in Society, 179(2):513–533,
  2016. doi: 10.1111/rssa.12115.

Henry Teicher. Identifiability of finite mixtures. The Annals of Mathematical Statistics, 34(4):
 1265–1269, 1963. doi: 10.1214/aoms/1177703862.

Zachary Terner and Alexander Franks. Modeling player and team performance in bas-
  ketball. Annual Review of Statistics and Its Application, 8:1–23, 2021. doi: 10.1146/
  annurev-statistics-040720-015536.

A. C. Thomas, Samuel L. Ventura, Shane T. Jensen, and Stephen Ma. Competing process hazard
  function models for player ratings in ice hockey. The Annals of Applied Statistics, 7(3):1497–1524,
  2013. doi: 10.1214/13-AOAS646.

Aki Vehtari, Andrew Gelman, and Jonah Gabry. Practical Bayesian model evaluation using leave-
 one-out cross-validation and WAIC. Statistics and Computing, 27(5):1413–1432, 2017. doi:
 10.1007/s11222-016-9696-4.

Aki Vehtari, Andrew Gelman, Daniel Simpson, Bob Carpenter, and Paul-Christian Bürkner. Rank-
 normalization, folding, and localization: An improved R ˆ︁ for assessing convergence of MCMC
 (with discussion). Bayesian Analysis, 16(2):667–718, 2021. doi: 10.1214/20-BA1221.

Wen-Chung Wang, Kuan-Yu Jin, Xue-Lan Qiu, and Lei Wang. Item response models for examinee-
 selected items. Journal of Educational Measurement, 49(4):419–445, 2012. doi: 10.1111/j.
 1745-3984.2012.00184.x.

Halbert White. Maximum likelihood estimation of misspecified models. Econometrica, 50(1):1–25,
 1982. doi: 10.2307/1912526.

Fan Yin, Jieying Jiao, Jun Yan, and Guanyu Hu. Bayesian nonparametric learning for point
  processes with spatial homogeneity: A spatial analysis of NBA shot locations. In Proceedings of
  the 39th International Conference on Machine Learning, volume 162 of Proceedings of Machine
  Learning Research, pages 25523–25551. PMLR, 2022. URL https://proceedings.mlr.press/
  v162/yin22a.html.




                                                  30
Contents of the Appendix
A Data processing                                                                                             33
  A.1 Data sets. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    33
  A.2 Preferred feet . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    34
  A.3 Locations, positions, and exposure. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .         34
  A.4 Shot covariates . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     35
  A.5 Provider comparison . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       35
B Proofs of the identifiability results                                                                       37
  B.1 The model in generative form . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .          37
  B.2 Representation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      39
  B.3 Finite mixtures of negative multinomial laws . . . . . . . . . . . . . . . . . . . . . . . .            40
  B.4 Distinct profiles and their labels . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      41
  B.5 Counts and conversion . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       42
  B.6 The deep layer . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      44
  B.7 Identifiability of the SDCDM . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .        45
  B.8 Ignoring informative shot selection . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .         46
C Computation                                                                                                 50
  C.1 Model quantities and priors . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       50
  C.2 The factorized likelihood . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       50
  C.3 Sampler and convergence . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .         52
  C.4 Profile probabilities and Monte Carlo error . . . . . . . . . . . . . . . . . . . . . . . . .           54
  C.5 Where position enters the model . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .         54
  C.6 Cost against full enumeration. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .        56
  C.7 Software and tests . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      56
D Simulation studies                                                                                          57
  D.1 Designs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .   57
  D.2 Recovery, shot choice, and prevalence . . . . . . . . . . . . . . . . . . . . . . . . . . . . .         58
  D.3 Truths outside the model . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .        61
  D.4 Shot volume and more seasons . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .          62
  D.5 Convergence . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     62
E The 2021/22 Premier League fit                                                                              64
  E.1 Parameters . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      64
  E.2 Posterior predictive checks . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       64
  E.3 Predictive benchmarks . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       65
  E.4 Comparison models . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .         67
  E.5 Decompositions and shot swaps . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .           68
  E.6 What attributes and game state are worth . . . . . . . . . . . . . . . . . . . . . . . . . .            70
  E.7 Sensitivity . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .   71
F Other data sets and forecasts                                                                               73
  F.1 Persistence across seasons . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      73
  F.2 Forecasting the next season . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       75
  F.3 Men’s leagues over one and two seasons . . . . . . . . . . . . . . . . . . . . . . . . . . .            76
  F.4 Women’s soccer . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      77


                                                      31
F.5 A third provider and a later era . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 77




                                                32
A     Data processing
This section documents the data processing behind Section 2. We describe the event data sets,
explain how preferred feet were assigned, and define the pitch coordinates, player positions, and
exposure. We also detail each provider’s shot covariates and compare providers on matches that
two of them recorded.

A.1    Data sets
Event data from professional matches record every shot with its location, striking body part, chance
context, and outcome, together with the lineups, substitutions, and goals used to rebuild each
player’s minutes. Our main analysis uses Wyscout event data covering all 380 matches of the
2021/22 English Premier League, from which 8,658 of the 9,140 recorded shots enter the Spatial
Deep Cognitive Diagnostic Model (SDCDM). We use Wyscout’s records of the 51 matches of
Euro 2020 to check these data against a second provider. The remaining data sets come from
StatsBomb, Wyscout (for 2017/18 and the 2018 World Cup), or Impect. Together, these data sets
allow us to assess the Premier League findings across other leagues and seasons, in women’s soccer,
and under alternative providers.
     StatsBomb’s 2015/16 release (StatsBomb, 2026) covers the Premier League, La Liga, Serie A,
and Ligue 1, together with Bayer Leverkusen’s 34 Bundesliga matches. Wyscout’s 2017/18 release
(Pappalardo et al., 2019b,a) covers those four leagues and the Bundesliga. For women’s soccer,
StatsBomb provides five leagues in 2023/24 and four seasons of the FA Women’s Super League (WSL;
2018/19, 2019/20, 2020/21, and 2023/24), in which players are followed across seasons through
consistent identifiers. In addition, Impect provides the 2023/24 German Bundesliga (Impect, 2026),
and StatsBomb’s 2023/24 Leverkusen data cover 34 of the same matches. Table A.1 lists every data
set.
     Wyscout’s 2021/22 Premier League exports comprise 8,694 open-play shots, 103 penalties, and
343 direct free kicks. Goals rebuilt from the event records match every official score, and on open-play
shots Wyscout’s own expected goals total 1,019 against 935 scored. To connect the two men’s
releases, we linked 1,329 of 2,311 outfield players in StatsBomb’s 2015/16 data to Wyscout’s 2017/18
records by name, nationality, club, and position. We reviewed the 300 most frequent shooters by
hand, and the resulting links cover 69% of players with at least 900 minutes in 2015/16, because
most unlinked players had left the five leagues. These links allow us to pool players under one
profile and to forecast the second season from the first.
     From these event records, we restricted the analysis to open-play shots and excluded penalties,
direct free kicks, direct corners, and kick-off shots because the laws of the game fix their locations.
We also excluded shots struck with parts of the body other than the feet and head (0.2% in
StatsBomb’s 2015/16 data) and shots from beyond 40 yards (0.6%). We assigned each remaining
shot to one of three striking modes, classifying it as a strong-foot shot (using the player’s preferred
foot), a weak-foot shot, or a header. We also divided the attacking area into three spatial zones.
The central zone covers the part of the penalty area within the width of the goal area, and the
wide zone covers the remainder of the penalty area. The outside zone consists of everything beyond
the penalty area. Of the 36,165 shots in StatsBomb’s 2015/16 data that enter the SDCDM, 41%
come from the central zone, 20% from the wide zone, and 39% from outside. By mode, 65% are
strong-foot shots, 18% are weak-foot shots, and 17% are headers. Because headers from outside the
penalty area are rare (18 in 2015/16), we treat them as structural zeros.


                                                  33
Table A.1: Event data sets. Shots and players are those that enter each fit: the open-play shots of outfield
players with a known position. The provider checks give the shots paired between the two providers. a Premier
League, La Liga, Serie A, Ligue 1, and Leverkusen’s Bundesliga matches. b The same four leagues and the
Bundesliga. c Five leagues; players are player–league units. d The four seasons above together; players are
player-seasons.

Data set                    Provider               Matches Shots Players Goals Goals per shot
Fitted
Premier League 2021/22   Wyscout                        380 8,658        495     935         0.108
Men’s leagues 2015/16a   StatsBomb                    1,551 36,165     2,311   3,501         0.097
Men’s leagues 2017/18b   Wyscout                      1,826 40,136     2,368   4,259         0.106
Women’s leagues 2023/24c StatsBomb                      771 19,244     1,415   2,062         0.107
FA WSL 2018/19           StatsBomb                      107 2,670        216     284         0.106
FA WSL 2019/20           StatsBomb                       87 2,115        215     226         0.107
FA WSL 2020/21           StatsBomb                      131 3,087        249     355         0.115
FA WSL 2023/24           StatsBomb                      132 3,411        268     393         0.115
FA WSL, four seasonsd    StatsBomb                      457 11,283       948   1,258         0.111
Bundesliga 2023/24       Impect                         306 7,686        461     861         0.112
Leverkusen 2023/24       StatsBomb                       34    874       350      99         0.113
Provider checks
World Cup 2018              StatsBomb, Wyscout            64   1,505
Euro 2020                   StatsBomb, Wyscout            51   1,138
Leverkusen 2023/24          StatsBomb, Impect             34     823


A.2     Preferred feet
Classifying a footed shot by mode requires knowing the player’s preferred foot, a field absent from
Wyscout’s 2021/22 Premier League and Euro 2020 exports. For the Premier League, we obtained
preferred feet first from Transfermarkt (dcaribou, 2026), matched by club and name, and used it for
this field alone without redistribution. Transfermarkt matches 499 of the 537 players and supplies a
right or left foot for 484 of them. For the rest, Wyscout’s 2017/18 records under the same player
identifiers supplied 19 more, and the majority foot of players with at least five footed shots added
another 5. We counted the 12 footed shots of the remaining 29 players as strong-foot shots. The
fifteen players that Transfermarkt lists as two-footed, including Son, keep the primary foot from
their 2017/18 record or shots, so strikes with the other foot remain weak-foot shots. Where two
sources give a foot, Transfermarkt agrees with 99.3% of the 282 feet from 2017/18 and 96.5% of the
114 inferred from shots. Under this assignment, 22.9% of the footed shots entering the SDCDM
from Wyscout’s 2021/22 Premier League data are weak-foot shots, close to the 21.9%, 22.7%, and
20.5% in StatsBomb’s 2015/16 data, Wyscout’s 2017/18 data, and StatsBomb’s Euro 2020 data.
Preferred feet for Euro 2020 were assigned from the same sources.

A.3     Locations, positions, and exposure
We mapped Wyscout’s coordinates piecewise linearly onto StatsBomb’s 120 × 80 yard frame between
the shared pitch markings (the penalty and goal areas, their side lines, and the penalty spot). For
the shot counts, a grid of 2-yard cells covers the 40 yards in front of the goal. Its cell edges lie
on the lines of the penalty and goal areas so that every cell falls in a single zone. Shot distances


                                                     34
and other lengths are reported in meters, whereas the grid and the 40-yard limit follow the pitch
markings set in yards by the laws of the game.
    We assigned each player to one of five positions (defender, central midfielder, wide player,
attacking midfielder, or forward), defined as the formation role held longest. Because Wyscout’s
2017/18 release records four coarse roles, we split its midfielders and forwards by the mean location
of their on-ball actions. This split reproduces StatsBomb’s five roles for 85.3% of linked World Cup
players.
    Because a player’s opportunity to shoot depends on playing time and match state, we recorded
each player’s minutes for each team across ten game states. These states cross five classes of score
difference from the team’s point of view (≤ −2, −1, 0, +1, and ≥ 2) with play before or after the
75th minute, extra time included. Whenever a goal is scored, the game state changes from the
following second. We reconstructed these minutes from lineups, substitutions, red cards, and goals,
and in the 2021/22 Premier League data they agree with Wyscout’s recorded minutes to a median
ratio of 0.997. After we repaired missing or overrunning stints, every 2021/22 team-match lies
within 0.7% of eleven players’ time.

A.4    Shot covariates
The conversion layer adjusts for how each chance arises. Every provider records assist and rebound
indicators, delivery type, possession start (corner, free kick, throw-in, or counter-attack), and match
context (home, late game, and score difference), with Impect recording counter-attacks as attacking
transitions. Deliveries include high balls and crosses for all three providers, through balls for
StatsBomb and Wyscout, and cut-backs for StatsBomb and Impect. Because Wyscout’s assist tags
mark only a quarter of the passes that StatsBomb links to a shot, we counted a Wyscout shot as
assisted when a teammate made the possession’s last delivery. In 2021/22, 84% of shots classified as
assisted by this rule follow a pass with a shot-assist, assist, or key-pass tag.
     Additional covariates depend on what each provider records. StatsBomb adds whether a shot is
first-time, under pressure, a one-on-one, or after a dribble. Its freeze frames give six more features:
the open share of the goal mouth (Pipping-Gamón et al., 2025), the goalkeeper’s distances from
the goal center and from the ball, a missing goalkeeper, the distance to the nearest defender, and
the number of defenders between the ball and the posts. Impect, with 18 covariates in all, adds
first-time shots, one-on-ones, open goals, pressure on a 0 to 1 scale, distance to the nearest opponent,
and opponents between the ball and the goal. Wyscout records no freeze frames and therefore adds
none of these extra covariates. None of the covariates is a function of location alone.

A.5    Provider comparison
Comparing fits from different providers requires checking that they record the same shots in the
same way. Three sets of matches were recorded by two providers each. StatsBomb and Wyscout
both recorded the 64 matches of the 2018 World Cup and the 51 matches of Euro 2020, and
StatsBomb and Impect both recorded Bayer Leverkusen’s 34 Bundesliga matches of 2023/24. We
paired matches, squads, and shots after removing each match set’s median clock offset, which lay
between −1.8 and 0.8 s. On shots paired by match, player, and time, the providers agree almost
completely on the fields that determine a shot’s mode and outcome (Figure A.1(a)). Goals agree in
99.9–100% of paired shots, headers in 99.5–100%, and the shooting foot in 99.1–100%.



                                                  35
  a Agreement on shared matches                              b Wyscout's offsets from StatsBomb by zone and mode
  Share of shots paired                                                       Counts (log rate)           Conversion (log odds)
   StatsBomb's
   Other provider's                                          Central
                                                              Strong foot
  Paired shots agree on                                       Weak foot
   Goal
   Header                                                     Header
   Shooting foot                                             Wide
   Zone                                                      Strong foot
   Corner possession                                         Weak foot
   Counter-attack                                            Header
   Assisted
  Linked players agree on                                    Outside
   Position                                                   Strong foot
   Preferred foot                                             Weak foot
                             85      90         95    100                   −0.4    0       0.4     0.8   −0.4     0   0.4   0.8
                                      Percent                                           Wyscout minus StatsBomb

     World Cup 2018, StatsBomb and Wyscout           Euro 2020, StatsBomb and Wyscout
     Leverkusen 2023/24, StatsBomb and Impect        Pooled 2015/16 and 2017/18 men's fit (b), with 95% interval


Figure A.1: Providers on shared matches. (a) StatsBomb’s agreement with Wyscout at the 2018 World
Cup (1,505 paired shots) and Euro 2020 (1,138), and with Impect on Leverkusen’s 2023/24 matches (823).
(b) Wyscout’s offsets from StatsBomb by zone and mode, in log shot rate and log odds of scoring, on the
shared World Cup matches and in the pooled men’s fit, with 95% intervals (Section F.3). The pooled offsets
also absorb two seasons of change.


    However, Wyscout omits a fifth to a quarter of central headers, almost all of which are misses.
At Euro 2020, for example, both providers record 27 header goals, whereas Wyscout records 168
central headers against StatsBomb’s 210. Wyscout also places shots slightly farther from goal,
raising mean shot distance at the 2018 World Cup by 1.86 ± 0.31 meters. On the paired open-play
shots of Euro 2020, the providers’ own expected goals sum to 107.5 for StatsBomb and 132.8 for
Wyscout, against 119 goals.
    In contrast, Impect aligns more closely with StatsBomb on Leverkusen’s 2023/24 Bundesliga
matches. Zone shares agree within 0.021, with disagreements at the edges of the central zone, and
conversion differs by 0.008 ± 0.015. To account for these differences, fits that pool more than one
provider add offsets ∆z,u by zone and mode to both the count log-intensity (3) and the conversion
log-odds (5). Every provider after the first takes its own such offsets, with the prior of Table C.1.
Figure A.1(b) compares the offsets estimated on the shared World Cup matches with those of the
pooled men’s fit (Section F.3).
    To check whether inferred player attributes depend on the data provider, we compare the
SDCDM fitted to StatsBomb’s Leverkusen matches with the fit to Impect’s full Bundesliga season.
For the 15 players with at least 900 minutes in both fits, posterior probabilities of the meta-attributes
and style attributes correlate at 0.73 to 0.97. Binary classifications of whether each player holds
an attribute likewise agree for 73% to 100% of these players (Table A.2). The estimated profiles
therefore describe the players rather than the conventions of the provider that recorded their shots.
Because one fit covers the 34 matches of one club and the other a full league season, the counts of
holders can still differ, as for box threat (7 against 3).




                                                              36
Table A.2: The same 15 Leverkusen players, with at least 900 minutes in both fits, under a fit to StatsBomb’s
34 Leverkusen matches of 2023/24 and a fit to Impect’s 2023/24 Bundesliga season: the number of players
holding each attribute (posterior probability above one half) in each fit, the share of players classified alike,
and the correlation of the posterior probabilities.

Attribute                Holders, StatsBomb / Impect        Classified alike   Correlation
Box threat                           7/3                          73%             0.75
Perimeter threat                     8/9                         80%              0.73
Central-box shooting                13 / 12                       80%             0.73
Wide-box shooting                    5/6                          93%             0.88
Long-range shooting                  13 / 9                      73%              0.93
Aerial threat                        7/3                          73%             0.87
Two-footed shooting                  7/5                          87%             0.97
Central finishing                   14 / 13                      93%              0.86
Wide-angle finishing                14 / 13                       93%             0.67
Long-range finishing                15 / 15                      100%             0.84


B     Proofs of the identifiability results
We prove Theorem 1 through five lemmas, which Section B.7 assembles. First, a player’s goals and
misses across the mark space form a mixture of 256 negative multinomial laws (Last and Penrose,
2017), one for each attribute profile (Lemma B.1). The identifiability of finite gamma mixtures
(Teicher, 1963) then recovers the frailty shape and the components of the mixture (Lemma B.2).
Next, contrasts among strong-foot, weak-foot, and header rates, which remain distinct under (A1)
and (A2), identify the style attributes of each component, and the share of goals among footed
shots identifies its finishing attributes (Lemma B.3). Comparisons across positions, feet, teams,
and rows determine the parameters that all players share (Lemma B.4), and Kruskal’s theorem
(Kruskal, 1977; Allman et al., 2009) identifies the deep layer under (A3) (Lemma B.5). Finally,
Section B.8 proves Proposition 2: a model of the goals alone, which ignores how the shots were
selected, is misspecified and inconsistent.

B.1     The model in generative form
Fix a player, condition on the player’s position and preferred foot, and drop the player index. A row
r records a team, a game state, an opponent, and an opposing goalkeeper; Tr is the time the player
spends on the pitch in that row, and R is the set of rows with Tr > 0. Summing Tr over opponents
and goalkeepers gives the exposure Ttg of Section 3.1. A bin b = (c, u) ∈ B is a cell and a mode. For
a style profile S, Λrb (S) denotes the intensity (3) with Tr in place of Ttg . Besides its row and bin, a
shot has a mark υ = (s, x), which records its exact location and its covariates and lies in a Borel
subset Υ of a Euclidean space. For a finishing profile F, θrb (υ; F) denotes the goal probability (5) of
a shot in row r and bin b with mark υ; it depends on the row through the opponent and goalkeeper
effects. For an attribute profile a = (S, F) ∈ {0, 1}8 and a frailty ω > 0, the model of Section 3
takes the following form.
(M1) The numbers Nrb of shots in row r and bin b are independent Poisson variables with means
       ωΛrb (S). Given these numbers, the marks of the shots are independent, and a shot in row r
       and bin b has mark distribution Mrb .


                                                       37
(M2) Given the shots and their marks, the outcomes are independent, and a shot in row r and bin
     b with mark υ is a goal with probability θrb (υ; F).
(M3) The frailty ω has the Gamma(ϱ, ϱ) law and is independent of the attributes, whose law is
     that of the deep layer (6),
                                     5                                 3
           p(a) =                         ϖk (w)Sk {1 − ϖk (w)}1−Sk         ϖ5+z (w)Fz {1 − ϖ5+z (w)}1−Fz
                      ∑︂            ∏︂                                ∏︂
                               πw
                    w∈{0,1}2        k=1                               z=1


        for a = (S, F), where ϖk (w) = σ ηk0 + ηk1 wpa(k) for the eight fine attributes, of which Fz is
                                               (︁             )︁

        attribute 5 + z.
     The identifiability theorem rests on the following assumptions. Lemmas B.1 and B.2 use only
(A5) and (A6).
(A1) Positivity. βz > 0 for every zone, τk > 0 for every style attribute, and ηk1 > 0 for every fine
       attribute.
(A2) Design support. B contains strong-foot bins in every zone, header bins in the central zone,
       and weak-foot bins in at least one zone.
(A3) Deep layer. Q(2) contains three copies of the 2 × 2 identity matrix after a permutation of its
       rows.
(A4) Conversion design. (a) In some row and bin, no linear combination of the covariates other
       than late game and score difference is a function of the location; that is, the conditional
       covariance of these covariates given s, averaged over s, is positive definite. Late game and
       score difference are fixed within a row by its game state, and their differences between rows
       that differ only in the game state span their space. (b) Within each zone, the laws of the
       location of shots in the different modes, and of shots in rows that differ only in the opponent
       and goalkeeper or only in the game state, are not mutually singular. (c) Team, opponent, and
       goalkeeper effects each sum to zero.
(A5) Exposure and frailty. The times Tr are observed, every pattern probability πw is positive, and
       ϱ ∈ (0, ∞).
(A6) Marks. The mark distributions Mrb do not depend on the attributes or the frailty.
     Conditions (A3) and (A4)(c), the sign restrictions in (A1), and the ranges of πw and ϱ in (A5)
hold by construction of the SDCDM. Conditions (A2) and (A4)(a)–(b), the observed minutes in
(A5), and the conditions of Theorem 1 on positions, preferred feet, and teams can be checked in the
shot and appearance tables.
     Condition (A4) treats the covariates according to how they vary. Late game and score difference
are functions of the game state, which a row fixes, so no row can meet the requirement of part (a)
for them. Their coefficients come instead from rows that differ only in the game state, just as the
opponent and goalkeeper effects come from rows that differ only in the opponent and goalkeeper.
For example, a match that is level before and after the 75th minute gives the late-game direction,
and a goal before the 75th minute gives the score-difference direction. Every other covariate varies
within rows. Home does so only in a row that pools both meetings with an opponent, which happens
when the same goalkeeper faces the player’s team in both, and part (a) needs only one such row and
bin. Part (b) concerns locations alone, because the proof removes the contribution of the covariates
first. The full mark distributions of two rows in different game states, or of a row of home matches
and a row of away matches, are mutually singular, whereas part (b) asks only that their location
distributions are not.


                                                        38
    Two assumptions are substantive. First, under (A6), a finisher who creates cleaner chances within
a cell, for instance through unrecorded separation from defenders, has that advantage absorbed
into βz . Simulation 3 examines the estimator when this assumption fails (Section D.3). Second,
requiring the deep-layer loadings to be positive rules out a style attribute and a finishing attribute
that move in opposite directions. We test this restriction with Simulation 3 and with a saturated
model fitted to the data (Sections D.3 and E.7).
    The likelihood of Section 3.3 differs from the likelihood of this generative model only by factors
that are free of the attributes, the frailty, and the parameters: the mark densities m Mrm bm (dυm ),
                                                                                    ∏︁

which involve none of them by (A6), and the multinomial split, with probabilities proportional to Tr ,
of each count Ntgb across opponents and goalkeepers. The two likelihoods are therefore proportional,
and the identification results below apply to the model as fitted.

B.2    Representation
Let H be a finite partition of Υ into measurable sets. The items are the triples ℓ = (r, b, H) with
H ∈ H, and Nℓ1 and Nℓ0 count the goals and misses among the shots in row r and bin b whose
marks lie in H. For an attribute profile a = (S, F), write
                          ∫︂                                                        ∫︂
      µℓ1 (a) = Λrb (S)        θrb (υ; F) Mrb (dυ),             µℓ0 (a) = Λrb (S)        {1 − θrb (υ; F)} Mrb (dυ),
                           H                                                         H

and µ(a) ∈ [0, ∞)J for the vector of these means, where J is the set of the 2|R||B||H| pairs of an
item and an outcome. For ϱ ∈ (0, ∞) and µ ∈ [0, ∞)J , NM(ϱ, µ) denotes the negative multinomial
law on {0, 1, 2, . . . }J : the law of a vector of counts whose entries, given a frailty ω ∼ Gamma(ϱ, ϱ),
are independent Poisson variables with means ωµ.

Lemma B.1 (Representation). Assume (M1)–(M3), (A5), and (A6), and write N for the vector of
goal and miss counts (Nℓ1 , Nℓ0 )ℓ .
   (i) Given the attributes a and the frailty ω, the counts Nℓ1 and Nℓ0 over all items are independent
       Poisson variables with means ωµℓ1 (a) and ωµℓ0 (a).
  (ii) Given the attributes a alone, N ∼ NM{ϱ, µ(a)}.
 (iii) The law of N is the finite mixture a∈{0,1}8 p(a) NM{ϱ, µ(a)}. Every weight p(a) is positive
                                            ∑︁

       and every µ(a) is non-zero.

Proof. (i) Fix (a, ω) and a row–bin pair (r, b), and let µ̄ = ωΛrb (S). By (M1)–(M2), given
Nrb = n, the pairs (υm , Ym ) of the n shots are independent and identically distributed with law
Mrb (dυ) θrb (υ; F)y {1 − θrb (υ; F)}1−y . The 2|H| sets H × {y} partition Υ × {0, 1}, so given Nrb = n,
the counts Nℓy of the items ℓ = (r, b, H) are multinomial with n trials and cell probabilities
ωµℓy (a)/µ̄, which sum to one. For counts nℓy summing to n,

                                                                 µ̄n        n!      ∏︂{︂ ωµℓy (a) }︂nℓy
                   Pr Nℓy = nℓy for all ℓ, y = e−µ̄
                     (︁                          )︁
                                                                     · ∏︁
                                                                 n!       ℓ,y nℓy ! ℓ,y    µ̄
                                                                             {ωµℓy (a)}nℓy
                                                      =         e−ωµℓy (a)
                                                          ∏︂
                                                                                           ,
                                                          ℓ,y
                                                                                 nℓy !

with ℓ running over the items of (r, b), so these 2|H| counts are independent Poisson variables with
means ωµℓy (a). Counts of different row–bin pairs are independent because the Nrb are independent

                                                            39
and the marks and outcomes of different shots are conditionally independent. In the language of
point processes, these are the restriction and marking theorems (Last and Penrose, 2017, Theorems
5.2 and 5.6).
   (ii) By (i), given a and ω, the entries of N are independent Poisson variables with means ωµ(a),
and by (M3) the frailty is independent of a and has the Gamma(ϱ, ϱ) law. This is the definition of
NM{ϱ, µ(a)}.
   (iii) The mixture is the law of total probability over a. Under (A5), every πw is positive, and
ϖk (w) ∈ (0, 1) because the deep-layer parameters are finite, so every p(a) is positive. The entries of
µ(a) sum to r,b Λrb (S), which is positive because every Tr is.
              ∑︁


   Lemma B.1 coarsens each shot’s mark to the set of H that contains it; the likelihood keeps the
exact marks, but the identification argument uses only the coarsened counts.

B.3     Finite mixtures of negative multinomial laws
Lemma B.2 (Mixtures of negative multinomial laws). Let ϱ, ϱ′ > 0. Let V and V ′ be finite sets of
vectors in [0, ∞)J , each containing a non-zero vector, and let p and p′ be positive weights on V and
V ′ that sum to one. If
                                  p(µ) NM(ϱ, µ) =       p′ (µ) NM(ϱ′ , µ)                        (B.1)
                              ∑︂                    ∑︂

                                 µ∈V                         µ∈V ′

as laws on {0, 1, 2, . . . }J , then ϱ = ϱ′ , V = V ′ , and p = p′ .

Proof. A direction that separates the components. For distinct µ, µ′ ∈ [0, ∞)J , the set {v :
⟨µ − µ′ , v⟩ = 0} is a hyperplane and has Lebesgue measure zero. Finitely many such sets cannot
cover the open orthant (0, ∞)J , so there is a v ∈ (0, ∞)J with ⟨µ, v⟩ ̸= ⟨µ′ , v⟩ for every pair of
distinct vectors µ, µ′ in V ∪ V ′ . Fix such a v and put Ξ(µ) = ⟨µ, v⟩. These values are non-negative
and distinct on V ∪ V ′ , and since v has positive entries, Ξ(µ) = 0 only for µ = 0.
    Generating functions along the direction. For real x ≤ x0 , where 1/x0 is the largest entry
of v, the vector 1 − xv has non-negative entries; for a count vector N, write (1 − xv)N for the
product of its entries raised to the powers given by the entries of N. Let N ∼ NM(ϱ, µ). Given the
frailty ω of the definition, the entries of N are independent Poisson variables with means ωµ, so
E{(1 − xv)N | ω} = exp{−xω Ξ(µ)}, and averaging over the Gamma(ϱ, ϱ) law of ω gives

                                                                     (1 + xΞ/ϱ)−ϱ   if 1 + xΞ/ϱ > 0,
                                                                 {︄
             E(1 − xv)   N
                             = Ψϱ,Ξ(µ) (x),      Ψϱ,Ξ (x) =
                                                                     +∞             otherwise.

Both computations hold in [0, ∞] because (1 − xv)N is non-negative. Integrating this function
against the two sides of (B.1) gives the identity in [0, ∞]

                              p(µ) Ψϱ,Ξ(µ) (x) =           p′ (µ) Ψϱ′ ,Ξ(µ) (x),                       (B.2)
                         ∑︂                        ∑︂
                                                                                    x ≤ x0 .
                        µ∈V                        µ∈V ′


     The largest component. Let Ξ̄ and Ξ̄′ be the largest values of Ξ on V and V ′ , attained at µ∗ ∈ V
and µ′∗ ∈ V ′ ; both are positive because each side has a non-zero mean vector. The left side of (B.2)
is finite exactly for x > −ϱ/Ξ̄, and the right side exactly for x > −ϱ′ /Ξ̄′ . Hence ϱ/Ξ̄ = ϱ′ /Ξ̄′ =: x∗ .




                                                           40
Every other component on the left has 1 − x∗ Ξ(µ)/ϱ = 1 − Ξ(µ)/Ξ̄ > 0, so its term stays bounded
as x ↓ −x∗ , and likewise on the right. As x ↓ −x∗ ,
                          {︂ (x + x∗ )Ξ̄ }︂−ϱ                        {︂ (x + x∗ )Ξ̄′ }︂−ϱ′
                    p(µ∗ )                      + O(1) = p′ (µ′∗ )                           + O(1).
                                 ϱ                                          ϱ′
Both leading terms tend to infinity, so their ratio tends to one. The ratio is a positive constant times
          ′
(x + x∗ )ϱ −ϱ , which forces ϱ = ϱ′ . Then Ξ̄ = Ξ̄′ , so µ∗ = µ′∗ by the choice of v, and p(µ∗ ) = p′ (µ′∗ ).
    The remaining components. Remove the matched terms from both sides of (B.2), and let Ξ̄
and Ξ̄′ now denote the largest values of Ξ on the remaining vectors of V and V ′ , or zero if none
remain. Both are smaller than the value just matched, so the two remaining sums are finite and
equal on (−x∗ , x0 ]. Each Ψϱ,Ξ is real-analytic on (−ϱ/Ξ, ∞), and on the whole line if Ξ = 0, so both
remaining sums are real-analytic on (−ϱ/ max(Ξ̄, Ξ̄′ ), ∞), which contains (−x∗ , x0 ]. By the identity
theorem, they agree on that interval. If Ξ̄ > Ξ̄′ , then the left sum tends to infinity as x ↓ −ϱ/Ξ̄
while the right sum stays bounded there, a contradiction, and likewise if Ξ̄′ > Ξ̄. Hence Ξ̄ = Ξ̄′ , and
if this common value is positive, the argument of the previous step, now with ϱ = ϱ′ , matches the
corresponding pair of components and their weights. Repeating the step removes every component
with a positive Ξ from both sides. Both sides of (B.2) are then constant, each equal to the weight
of its zero mean vector, or to zero if it has none. The constants agree, so either both sides have a
zero mean vector, with equal weights, or neither has. Hence V = V ′ and p = p′ .

    For Ξ > 0, Ψϱ,Ξ is the Laplace transform of Ξω, which has a gamma law, so the proof above is
the form of finite gamma mixture identifiability (Teicher, 1963) needed for the counts. Applied to
Lemma B.1(iii), after merging the profiles that share a mean vector, Lemma B.2 shows that the law
of a player’s goal and miss counts determines the frailty shape ϱ, the distinct vectors among the
µ(a), and for each of them the total probability of the profiles that share it.

B.4     Distinct profiles and their labels
Write a = (S1 , . . . , S5 , F1 , F2 , F3 ) in the order of Section 3.1: Sz and Fz are the shooting and
finishing attributes of zone z ∈ {1, 2, 3} (central, wide, outside), S4 is aerial threat, and S5 two-
footed shooting. An item ℓ = (r, b, H) is a strong-foot, weak-foot, or header item of zone z when its
bin has that mode and its cell lies in zone z. For an item with Mrb (H) > 0, write

                Λℓ (a) = µℓ1 (a) + µℓ0 (a) = Λrb (S) Mrb (H),                θ̄ℓ (a) = µℓ1 (a)/Λℓ (a)

for the item’s expected number of shots and the share of them that are goals. Both are functions of
the mean vector µ(a), and every row–bin pair has an item with Mrb (H) > 0, because the sets of H
partition Υ.

Lemma B.3 (Distinct profiles and their labels). Assume (M1)–(M3), (A1), (A2), (A5), and (A6),
and let 0 denote the profile without any attribute.
   (i) For a strong-foot item of zone z, Λℓ (a) = Λℓ (0) eτz Sz . For a header item of the central zone,
       Λℓ (a) = Λℓ (0) eτ1 S1 +τ4 S4 , and for a weak-foot item of zone z, Λℓ (a) = Λℓ (0) eτz Sz +τ5 S5 .
  (ii) For a strong-foot or weak-foot item of zone z, θ̄ℓ (a) depends on a only through Fz , and it is
       strictly larger when Fz = 1.
 (iii) The map a ↦→ µ(a) is injective, and the profile of each element of the set V = {µ(a) : a ∈
       {0, 1}8 } is determined by the element and the set alone.

                                                         41
Consequently, the law of a player’s goal and miss counts determines ϱ, the weight p(a) and mean
vector µ(a) of every profile, and the style lifts τ1 , . . . , τ5 .

Proof. (i) By (3), log Λrb (S) − log Λrb (0) = k τk qkS (z, u) Sk for a bin b = (c, u) with c in zone z. A
                                               ∑︁

strong-foot shot from zone z activates only Sz , a header from the central zone activates S1 and S4 ,
and a weak-foot shot from zone z activates Sz and S5 (Table 2). Multiplying by Mrb (H) gives the
three formulas.
    (ii) For a footed shot from zone z, (5) gives θrb (υ; F) = σ{χrb (υ) + βz Fz }, where χrb (υ) collects
the terms that do not involve the attributes. The logistic function is strictly increasing and βz > 0
by (A1), so θrb (υ; F) depends    on F only through Fz and is strictly larger when Fz = 1, for every υ.
The same holds for θ̄ℓ (a) = H θrb (υ; F) Mrb (dυ)/Mrb (H).
                               ∫︁

    (iii) By (A2), choose a strong-foot item ℓz of each zone z, a header item ℓ4 of the central zone,
and a weak-foot item ℓ5 of some zone z5 , each with Mrb (H) > 0. For µ ∈ V define the labels
• Sz (µ) = 1, for z = 1, 2, 3, if Λℓz (µ) is the larger of the two values that Λℓz takes on V;
• S4 (µ) = 1 if Λℓ4 (µ) is the larger of the two values that Λℓ4 takes on the elements of V with the
    same label S1 as µ, and S5 (µ) likewise with ℓ5 and Sz5 ;
• Fz (µ) = 1 if θ̄ℓz (µ) is the larger of the two values that θ̄ℓz takes on V;
and each label is 0 otherwise. By (i), Λℓz takes the value Λℓz (0) on the profiles with Sz = 0 and
the larger value Λℓz (0) eτz on those with Sz = 1, since τz > 0, so Sz (µ(a)) = Sz . On the profiles
that share a value of S1 , Λℓ4 takes the values Λℓ4 (0)eτ1 S1 and Λℓ4 (0)eτ1 S1 +τ4 , and the larger belongs
to S4 = 1; the same argument applies to S5 , and by (ii) to Fz . Every attribute of a is therefore a
function of µ(a) and V, so distinct profiles have distinct mean vectors and each element of V carries
its own profile.
     For the consequence, Lemma B.2 applied to Lemma B.1(iii) determines ϱ, the set V, and the
weight of each element; by (iii) no two profiles share an element, so the weight of µ(a) is p(a).
Finally, τz is the logarithm of the ratio of the two values of Λℓz , and τ4 and τ5 are found in the same
way within the groups of profiles with equal S1 and equal Sz5 .

   Aerial threat and two-footed shooting are never active on their own: every shot that measures
them also measures a zone’s shooting attribute. Part (iii) handles them by comparing profiles that
agree on that zone attribute, so the activation matrix of the counts need not contain the identity
matrix. The positive lifts in (A1) fix the direction of every label, so no attribute can have its zero
and one exchanged.

B.5    Counts and conversion
The parameters of the counts and of conversion are shared by all players, so this step combines
the laws of players with different positions, feet, and rows. By Lemma B.3, each of these laws
determines the mean vector of every profile, and in particular the expected shots Λℓ (a) and goal
shares θ̄ℓ (a) of every item.
   For a shot with mark υ = (s, x) in a bin of mode u and zone z, and in a row with opponent o
and goalkeeper h, write the conversion log-odds (5) with every finishing attribute off as

             χrb (υ) = B(s) + εu,z + x⊤ γ − δo − κh ,       B(s) = α0 + d(s)⊤ ϑ0 + Z0 (s),

where εu,z = 0 for strong-foot shots. Split the covariates as x = (xW , xG ), and γ = (γW , γG ) alike,
where xG holds late game and score difference and xW the other covariates. A row fixes its game

                                                    42
state, so xG takes one value xG,r on all the shots of row r. The opponent–goalkeeper graph joins
every opponent to the goalkeepers who face shots for it.

Lemma B.4 (Counts and conversion). Assume (M1)–(M3) and (A1)–(A6). Suppose the law of the
goal and miss counts is known for players of every position and foot, every position includes players
whose preferred foot is known, every two teams field players of a common position and foot, every
game state is observed for a player who also plays the reference state for the same team, and chains
of rows that differ only in the opponent and goalkeeper connect any two opponent–goalkeeper pairs
that face shots.
   (i) The intensity Λrb (0) of every row and bin is determined, and with it the team effects ψt , the
       state effects ξg,z , the mode baselines au (c), the position offsets ρP,z , and the side effects νP .
  (ii) For every row and bin, χrb (υ) is determined for Mrb -almost every mark υ. So are the finishing
       lifts βz , the covariate coefficients γ, and the mode offsets εu,z .
 (iii) The location function B, on the support of the shot locations, and the pair sums δo + κh of
       the pairs that face shots are determined up to one common constant. When the opponent–
       goalkeeper graph is connected, the sum-to-zero constraints of (A4) fix that constant, and δ
       and κ are determined separately.

Proof. (i) For the profile 0, summing the expected shots of the items of a row–bin pair gives
  H∈H Λ(r,b,H) (0) = Λrb (0)    H Mrb (H) = Λrb (0). By (3),
∑︁                           ∑︁


                     log Λrb (0) − log Tr = ψt + ξg,z(c) + au (c) + ρP,z(c) + νP f ς(c)

for a player of position P and foot f in a row of team t and state g, and a bin b = (c, u).
• Side effects. The count fields are symmetric, so the mirror cell c̄ of c lies in the same zone and
   has au (c̄) = au (c). The difference between c and c̄ is therefore 2νP f ς(c), which determines νP
   from any player of position P whose preferred foot is known.
• State effects. For a player who plays state g and the reference state g0 for the same team, the
   difference between the two gives ξg,z − ξg0 ,z = ξg,z , because the reference state has ξg0 ,z = 0.
• Team effects. Players of a position and foot that two teams have in common give ψt − ψt′ for
   every pair of teams, and the team effects sum to zero.
• Position offsets and mode baselines. What remains is au (c) + ρP,z(c) , with ρ = 0 for the reference
   position.
    (ii) Fix a row–bin pair and a sequence of finite partitions of Υ that refine one another and
together generate its Borel sets. The goal share of the set of the partition that contains υ is
the conditional expectation of θrb (· ; F) given that set under Mrb . By the martingale convergence
theorem, it converges to θrb (υ; F) for Mrb -almost every υ as the partitions are refined. Lemma B.3
applies to every partition, so θrb (υ; F) is determined for every finishing profile.
• Finishing lifts. For a footed bin of zone z, βz is the difference of the log-odds with Fz = 1 and
   with Fz = 0, and χrb (υ) is the log-odds with Fz = 0; a header’s goal probability gives χrb (υ)
   directly.
• Covariate coefficients within rows. In the row and bin of (A4)(a), xG is constant, so χrb (s, x) −
   E{χrb (s, x) | s} = {xW −E(xW | s)}⊤ γW . Multiplying by xW −E(xW | s) and taking expectations
   gives γW , because the averaged conditional covariance of xW is positive definite.
• A function of the location. For every row r and every bin b of mode u in zone z,
                                         ⊤                     ⊤
                           χrb (s, x) − xW γW = B(s) + εu,z + xG,r γG − δ o − κ h

                                                    43
   depends on the mark only through the location s, and it is determined for Mrb -almost every
   mark.
• Mode offsets. On the common part of the location supports in (A4)(b), this function for a bin of
   mode u minus the same function for the strong-foot bin of the same cell and row is εu,z .
• Covariate coefficients across game states. Once εu,z is subtracted, the function for a row r minus
   the function for a row r′ that differs from r only in the game state is (xG,r − xG,r′ )⊤ γG on the
   common part of their location supports in (A4)(b). By (A4)(a), these differences span the space
   of xG , so they determine γG .
    (iii) After (ii), subtracting εu,z and xG,r
                                            ⊤ γ from the function of the location leaves B(s)−(δ +κ ),
                                                G                                               o  h
which is therefore known on the support of every row. By (A4)(b), two rows that differ only in their
opponent and goalkeeper give the difference of their pair sums, and chains of such rows connect any
two pairs that face shots. The pair sums are therefore known up to a common constant, and B up
to the same constant.
• Freedom within a component. Within a connected component of the opponent–goalkeeper graph,
   the sums are unchanged when every opponent effect in the component moves up by a constant
   and every goalkeeper effect in it moves down by the same constant.
• Connected graph. With one component, the two sum-to-zero constraints leave no freedom in that
   constant or in the common constant.

    In the data, each goalkeeper faces shots for one team, so the opponent–goalkeeper graph splits
by team. Up to the common constant of part (iii), the outcomes then determine each team’s
combined defensive and goalkeeping effect and the differences between goalkeepers of the same
team, whereas the split between a team’s defense and its goalkeepers comes from the priors. The
location function B, in turn, is determined only where shots are taken. Neither limitation affects
any quantity reported in Section 6, because the players’ attribute probabilities, the finishing lifts,
and the decompositions are all identified.

B.6    The deep layer
By Lemma B.3, the law of a player’s counts determines the attribute law p of (M3). That law is a
latent class model:
• the four patterns w of the meta-attributes are the classes;
• the eight fine attributes are independent given the pattern;
                                                                                  (0)
• attribute k depends on the pattern only through its parent. Its probability is ϖk = σ(ηk0 ) when
                              (1)
   the parent is absent and ϖk = σ(ηk0 + ηk1 ) when it is present.
Lemma B.5 (Deep layer). Assume (M3), (A1), (A3), and (A5). Then p determines the pattern
probabilities πw and the parameters ηk0 and ηk1 of every fine attribute, and no pattern can be
relabeled.
                                                                            (0)   (0)            (1)   (1)
Proof. For a fine attribute k, let Φk be the 2×2 matrix with rows (1−ϖk , ϖk ) and (1−ϖk , ϖk ):
                                                                                         (1)   (0)
the law of Ak when its parent is absent and when it is present. Its determinant is ϖk − ϖk , which
is positive because ηk1 > 0 by (A1).
    Three groups of attributes. By (A3), attributes k1 , k2 , k3 have the first meta-attribute as parent
and attributes k1′ , k2′ , k3′ the second. Group the attributes into V1 = (Ak1 , Ak1′ ), V2 = (Ak2 , Ak2′ ),
and V3 , which holds Ak3 , Ak3′ , and the remaining attributes. Given the pattern, the three groups
are independent.

                                                    44
• V1 and V2 . With the patterns ordered as (w1 , w2 ), the matrices of conditional probabilities of V1
   and V2 are the Kronecker products Φk1 ⊗ Φk1′ and Φk2 ⊗ Φk2′ , which are invertible.
• V3 . Summing the columns of its matrix over the values of the remaining attributes gives the
   invertible matrix Φk3 ⊗ Φk3′ . Summing columns cannot raise the rank of a matrix with four rows,
   so V3 ’s matrix also has rank four.
    Kruskal’s theorem. Each matrix has Kruskal rank four, the number of patterns, and every
pattern probability is positive by (A5). The Kruskal ranks sum to 12 ≥ 2 · 4 + 2, so Kruskal’s
theorem (Kruskal, 1977), in the form of Allman et al. (2009, Theorem 1 and Corollary 2), applies.
The law of (V1 , V2 , V3 ), which p determines, therefore determines the pattern probabilities and the
three conditional matrices, up to one permutation of the patterns.
    Labels. The positive loadings fix the permutation.
                                                                                (1)
• Over the four patterns, a child of the first meta-attribute has probability ϖk on the two patterns
                                            (0)
   with w1 = 1 and the smaller value ϖk on the other two. The patterns with the larger value
   therefore have w1 = 1.
• A child of the second meta-attribute identifies w2 in the same way.
                                                                (0)       (1)
With the patterns labeled, the conditional matrices give ϖk and ϖk for every attribute, and
                      (0)                  (1)          (0)
hence ηk0 = logit ϖk and ηk1 = logit ϖk − logit ϖk .

    In the model of Section 3, box threat is the parent of three fine attributes and perimeter threat
of five, so (A3) holds; the argument above is the special case of Gu (2024) that the model needs.

B.7    Identifiability of the SDCDM
Theorem 1 (Identifiability of the SDCDM). Assume (M1)–(M3), (A1)–(A6), and the conditions
of Lemma B.4 on positions, feet, teams, game states, and rows. Given each player’s position, foot,
and rows, the law of the players’ shots, marks, and outcomes determines the following, with no
attribute or pattern relabeled:
   (i) the frailty shape ϱ, the pattern probabilities πw , and the deep-layer parameters ηk0 and ηk1 ;
  (ii) the style lifts τk and the attribute-free count intensities, with the team, state, position, and
       side effects and the mode baselines;
 (iii) the finishing lifts βz , the covariate coefficients γ, the mode offsets εu,z , and the conversion
       log-odds of every shot;
  (iv) the location function B and the opponent and goalkeeper effects, to the extent stated in
       Lemma B.4(iii).

Proof. Fix a finite partition of the marks.
• Lemma B.1 writes each player’s goal and miss counts as a mixture of negative multinomial laws
  over the 256 attribute profiles.
• Lemma B.2 determines the mixture’s shape ϱ, its distinct mean vectors, and their weights.
• Lemma B.3 shows that the profiles have distinct mean vectors and labels each one. This
  determines p(a) for every profile, and the style lifts.
• Lemma B.4, which refines the partition, determines the count intensities and the conversion
  model.
• Lemma B.5 determines πw , ηk0 , and ηk1 from p.




                                                  45
B.8    Ignoring informative shot selection
The conversion-only comparison model keeps the finishing block and treats each player’s shots, with
their rows, bins, and marks, as fixed. For a player whose shots m = 1, . . . , n fall in rows rm and
bins bm , with marks υm and outcomes Ym , it models the outcomes as
                                     n
       L̃(Y) =                            θ̃m (F)Ym {1 − θ̃m (F)}1−Ym ,         θ̃m (F) = θ̃rm bm (υm ; F),   (B.3)
                   ∑︂               ∏︂
                            p̃(F)
                 F∈{0,1}3           m=1

where p̃ is a law on the finishing profiles and θ̃rb (υ; F) is a goal probability of the form (5) with
parameters of its own. The weights p̃(F) are the same for every player, whatever the player’s shots.
   Under the joint model, write N = (Nrb )r∈R,b∈B for a player’s shot counts. By (M1) the counts
depend on the attributes only through the style profile, by (M2) the outcomes depend on them only
through the finishing profile, and by (A6) the mark distributions depend on neither. Given the
shots, the outcomes therefore have the law
                                                                  n
                   Pr(Y | shots) =                                     θm (F)Ym {1 − θm (F)}1−Ym ,            (B.4)
                                             ∑︂                  ∏︂
                                                      p(F | N)
                                           F∈{0,1}3              m=1

where θm (F) = θrm bm (υm ; F) and p(F | N) is the posterior law of the finishing profile given the
counts. The two laws differ in their weights: the conversion-only weights do not depend on how
often, or from where, a player shoots.
Proposition 2 (Ignoring informative shot selection). Assume (M1)–(M3), (A1), (A2), (A5), and
(A6), and let the finishing attribute Fz of zone z share its parent with a style attribute Sk .
   (i) The conversion-only likelihood, which conditions on the observed shots, is misspecified: for
       every row r and every footed bin b of zone z, the posterior probability Pr(Fz = 1 | N = n) is
       not constant on the count vectors n with nrb ≥ 1. Consequently, no law of the form (B.3),
       whatever its weights and goal probabilities, is the law (B.4) of the outcomes given the shots.
  (ii) Its estimates can be inconsistent: in the two-class model of Lemma B.6, the joint model for
       one row and one strong-foot bin, the conversion-only estimator of the finishing prevalence,
       baseline, and lift, on a compact parameter set with the truth in its interior, converges to values
       other than the truth, and so does its posterior when that limit is unique and the model is
       locally asymptotically normal there.
   In the model of Section 3, each zone’s finishing attribute shares its parent with the zone’s
shooting attribute: box threat in the central zone, perimeter threat in the wide and outside zones.
Part (i) therefore applies to every zone.
Proof of Proposition 2(i). The counts inform the finishing attribute. For a style profile S ∈ {0, 1}5 ,
let p(· | S) be the law of N given that the player’s style profile is S. Given the style profile and ω,
the counts are independent Poisson variables with means ωΛrb (S), so p(· | S) = NM{ϱ, Λ(S)} with
Λ(S) = (Λrb (S))r,b , as in Lemma B.1(ii). By Lemma B.3(i), Λ(S) determines S: the strong-foot
bins of the three zones give S1 , S2 , S3 , and given these a central header bin gives S4 and a weak-foot
bin gives S5 . Distinct style profiles therefore have distinct vectors Λ(S).
    Suppose that Pr(Fz = 1 | N = n) = C for every n with nrb ≥ 1. Given the style profile, the
counts do not depend on the finishing profile, so
                              Pr(Fz = 1, N = n) =                Pr(Fz = 1, S) p(n | S),
                                                           ∑︂

                                                            S


                                                            46
and the supposition becomes S US p(n | S) = 0 for nrb ≥ 1, with US = Pr(S){Pr(Fz = 1 | S) − C}.
                               ∑︁

The negative multinomial probabilities satisfy
                                                          ϱ + |n| Λrb (S)
                             p(n + 1rb | S) = p(n | S)                       ,
                                                          nrb + 1 ϱ + |Λ(S)|
where 1rb is the indicator vector of (r, b) and | · | sums the entries. The supposition at n + 1rb
therefore gives S US Λrb (S){ϱ + |Λ(S)|}−1 p(n | S) = 0 for every n.
                ∑︁

    The laws p(· | S) are linearly independent. If a linear combination of them vanishes and
some coefficient is not zero, moving the negative terms to the other side equates two non-negative
measures, whose total masses are then equal and positive. Divided by that mass, they are mixtures
of negative multinomial laws with the common shape ϱ and disjoint sets of distinct mean vectors,
which Lemma B.2 rules out. Hence US Λrb (S) = 0, and so US = 0 because Λrb (S) > 0, for every S.
Every style profile has positive probability by Lemma B.1(iii), so Pr(Fz = 1 | S) = C for every S:
Fz is independent of S.
    That contradicts the deep layer. Let wpa(k) be the common parent of Fz and Sk . Given the
meta-attributes, Fz and Sk are independent, with probabilities ϖ5+z (w) and ϖk (w) (in the order
of Section B.4, Fz is fine attribute 5 + z) that depend on w only through wpa(k) , so
                                                                   {︁ (1)     (0) }︁{︁    (1)      (0) }︁
      Cov(Fz , Sk ) = Cov{ϖ5+z (w), ϖk (w)} = Var(wpa(k) ) ϖ5+z − ϖ5+z                   ϖk − ϖ k           > 0,
because wpa(k) is not degenerate by (A5) and both differences are positive by (A1).
    Misspecification. Choose n and n′ with nrb , n′rb ≥ 1 and different posterior probabilities of
Fz = 1; every count vector has positive probability. For a footed shot of zone z, the goal probability
                                                           (0)       (1)
depends on F only through Fz (Lemma B.3(ii)); write θrb (υ) < θrb (υ) for its two values. Under
(B.4), a shot in row r and bin b with mark υ is a goal, given the shots, with probability
                               (0)                        {︁ (1)        (0)
                              θrb (υ) + Pr(Fz = 1 | N) θrb (υ) − θrb (υ) ,
                                                                              }︁


and under (B.3) with probability F p̃(F) θ̃rb (υ; F), which does not depend on N. Given N = n or
                                     ∑︁

N = n′ , the mark of such a shot has the same law Mrb by (M1). If the two laws of the outcomes
agreed for almost every shot record, the two probabilities would agree for Mrb -almost every υ under
both count vectors, which forces the two posterior probabilities to be equal.

   The second part rests on the joint model for a player observed in one row and one strong-foot
bin of zone z whose shots share one mark. That bin measures only the zone’s shooting attribute
S = Sz and finishing attribute F = Fz (Lemma B.3(i)–(ii)); the other attributes integrate out, and
S and F share a parent w. In this two-class model:
• w ∼ Bernoulli(π) with 0 < π < 1; given w, S and F are independent with Pr(S = 1 | w) =
   σ(ηS0 + ηS1 w) and Pr(F = 1 | w) = σ(ηF 0 + ηF 1 w), where ηS1 , ηF 1 > 0;
• given (w, S, F ) and a frailty ω ∼ Gamma(ϱ, ϱ), the number of shots N is Poisson with mean
   ωΛS , where Λ0 > 0, Λ1 = Λ0 eτ , and τ > 0;
• given N and F , the number of goals is G ∼ Binomial(N, θF ), with θF = σ(α0 + βF ) and β > 0.
The conversion-only model of the goals given the shots is the two-component binomial mixture
      pΘ̃ (n1 | n) = ϖ̃ Bin{n1 ; n, σ(α̃0 + β̃)} + (1 − ϖ̃) Bin{n1 ; n, σ(α̃0 )},         Θ̃ = (ϖ̃, α̃0 , β̃),
with true value Θ̃⋆ = (ϖ, α0 , β), where ϖ = Pr(F = 1). Write Q(Θ̃) = E log pΘ̃ (G | N ) for its
expected log-likelihood under the law of (N, G).

                                                     47
Lemma B.6 (Two classes). In the two-class model, ∂Q/∂ ϖ̃ > 0 at Θ̃⋆ .

Proof. Write pF (n1 | n) = Bin(n1 ; n, θF ) for F = 0, 1, so that pΘ̃⋆ = ϖp1 + (1 − ϖ)p0 , and
W (n) = Pr(F = 1 | N = n). The goals depend on (w, S, ω) only through F and N , so

         Pr(G = n1 | N = n) = W (n) p1 + {1 − W (n)} p0 = pΘ̃⋆ + {W (n) − ϖ}(p1 − p0 ).

The score ∂ϖ̃ log pΘ̃ = (p1 − p0 )/{ϖ̃p1 + (1 − ϖ̃)p0 } is bounded by max{1/ϖ̃, 1/(1 − ϖ̃)}, uniformly
for ϖ̃ near ϖ, so the derivative passes under the expectation. Since n1 (p1 − p0 ) = 0,
                                                                        ∑︁

                                                                     n
     ∂Q ⋆                                                              {p1 (n1 | n) − p0 (n1 | n)}2
          (Θ̃ ) =     Pr(N = n){W (n) − ϖ} I(n),           I(n) =
                  ∑︂                                                ∑︂
                                                                                                      .
     ∂ ϖ̃         n≥0                                               n1 =0
                                                                                pΘ̃⋆ (n1 | n)

As E W (N ) = Pr(F = 1) = ϖ, the right side is Cov{W (N ), I(N )} = 12 E[{W (N ) − W (N ′ )}{I(N ) −
I(N ′ )}] for an independent copy N ′ of N . Both functions increase strictly.
• Frequent shooters are more often finishers. Given S, N is negative binomial with shape ϱ and
   mean ΛS , so Pr(N = n | S = 1)/ Pr(N = n | S = 0) is a constant times the nth power of
   {Λ1 /(ϱ + Λ1 )}/{Λ0 /(ϱ + Λ0 )}, which exceeds one because τ > 0. Hence Pr(S = 1 | N = n)
   increases strictly with n. As F and N are independent given S,

     W (n) = Pr(F = 1 | S = 0)
                                    + {Pr(F = 1 | S = 1) − Pr(F = 1 | S = 0)} Pr(S = 1 | N = n),

  and the difference in braces, which equals Cov(F, S)/Var(S), is positive as in part (i).
• Their goals say more about their finishing. Let F ′ be a class with Pr(F ′ = 1) = ϖ; given F ′ ,
  let Y1′ , Y2′ , . . . be independent outcomes with goal probability θF ′ , and let Gn = Y1′ + · · · + Yn′
  and Ŵn = Pr(F ′ = 1 | Y1′ , . . . , Yn′ ) = ϖp1 (Gn | n)/pΘ̃⋆ (Gn | n). Then (p1 − p0 )/pΘ̃⋆ =
  (Ŵn − ϖ)/{ϖ(1 − ϖ)} at n1 = Gn , so I(n) = Var(Ŵn )/{ϖ(1 − ϖ)}2 . The posterior probabilities
  form a martingale, so Var(Ŵn+1 ) = Var(Ŵn ) + E(Ŵn+1 − Ŵn )2 , and the increment is not zero:
  given Y1′ , . . . , Yn′ , Ŵn+1 takes different values for Yn+1
                                                              ′   = 0 and Yn+1
                                                                            ′   = 1, because 0 < Ŵn < 1
  and θ0 ̸= θ1 .
Every n ≥ 0 has positive probability, so N =       ̸ N ′ with positive probability, and there the product
{W (N ) − W (N )}{I(N ) − I(N )} is positive.
                       ′               ′


Proof of Proposition 2(ii). By Lemma B.6, Q has a non-zero derivative at Θ̃⋆ , an interior point
because 0 < ϖ < 1, so Θ̃⋆ does not maximize Q. On a compact parameter set that contains Θ̃⋆ in
its interior, the conversion-only maximum-likelihood estimator from independent players converges
to the set of maximizers of Q (White, 1982). When the maximizer is unique and the model is locally
asymptotically normal there, the posterior concentrates around it (Kleijn and van der Vaart, 2012).
In both cases the limit is not Θ̃⋆ .

    Direction and size. With the conversion parameters at their true values, the expected log-
likelihood increases with ϖ̃ at ϖ̃ = ϖ. Under the conversion-only likelihood, information about
finishing comes mainly from frequent shooters, whose goals are informative, and frequent shooters
are more often finishers. Figure B.1 shows both functions and the limit in a two-class model whose
parameters resemble the fitted ones: 30 matches, 0.6 shots per match without the style attribute, a
frailty shape of 7, a parent present for 40% of players, deep-layer intercepts of −1.5 for style and 0

                                                    48
  a Finishing given the shot count
 W(n) = Pr(F = 1 | N = n)                                                b Separation by the goals           c Conversion-only limit
                                                                                                                                                                        β, matches




                                                                                                            Limit of the prevalence
                            0.75                                                                                                      0.70
                                                                                2.0                                                                                     0.5, 10
                            0.70                                                                                                      0.68                              0.5, 30
                                                                                1.5                                                                                     1.0, 10
                            0.65                                                                                                      0.66




                                                                         ℐ(n)
                                                                                1.0                                                                                     1.0, 30
                            0.60                          ϖ = 0.607
                                                                                                                                      0.64

                            0.55                                                0.5                                                   0.62
                                                 law of the shot count
                            0.50                                                0.0                                                   0.60 truth 0.607
                                   0   20   40    60    80 100                        0   20 40 60 80 100                                    0.0   0.5     1.0    1.5
                                            Shots n                                          Shots n                                               Style lift τ


Figure B.1: The conversion-only estimator in the two-class model of Lemma B.6 (parameters in the text,
with a style lift of 0.9 and a finishing lift of 0.5 in panels (a) and (b)). (a) The posterior probability W (n)
that a player with n shots has the finishing attribute, against its prevalence ϖ = 0.607, with the distribution
of n shaded. (b) I(n), measuring how well the goals from n shots separate finishers from the rest. (c) The
limit of the conversion-only estimator of the prevalence as the style lift τ grows, for two finishing lifts and
two exposures; without selection (τ = 0), the limit equals the truth.


for finishing with loadings of 3.5 and 1.2, and conversion of 0.12 without the finishing attribute. For
style lifts of 0.5 to 1.5, finishing lifts of 0.5 and 1, and 10 or 30 matches, the limit exceeds the true
prevalence of 0.607 by 0.02 to 0.08, more so when selection is stronger and when each player’s goals
are less informative (fewer matches, a smaller lift), while the baseline moves by at most 0.033 and
the lift by at most 0.014. The bias vanishes when τ = 0 or a deep loading is zero, for then W is
constant, and when β = 0, for then I ≡ 0. The bias is a property of the limit and does not shrink
as players are added.
     The joint model. The joint law of (N, G) identifies ϖ, α0 , and β in the two-class model. For n ≥ 3,
the law of G given N = n is a two-component binomial mixture, which determines its components
θ0 and θ1 and its weight W (n) (Teicher, 1963), and ϖ = E W (N ). Under (A6), modeling the shot
generation process alongside conversion therefore removes the selection bias. In missing-data terms,
which shots are observed depends on the latent class, a mechanism that Sportisse et al. (2024) call
MNARz, under which the selection process must be modeled jointly with the outcomes.
     Prevalence in a single season. Identity (13) also explains why the prevalence of a finishing
attribute is difficult to estimate from a single season, even under the SDCDM. For shots of given
difficulty, the goal rate depends on the prevalence and the finishing lift almost entirely through their
product. Consequently, a common attribute with a small lift and a rare attribute with a large lift
yield nearly the same expected number of goals. Distinguishing the two requires enough shots per
player to detect the extra variation between players that a mixture generates, and goals occur too
rarely over one season to provide it. When a conversion-only model is fitted to the 2015/16 men’s
leagues under an N (0, 1) prior, the prevalence log-odds keep posterior standard deviations of 0.95
to 1.04, essentially the prior standard deviation (Section E.4). Under the SDCDM, each player’s
shot counts update the individual weight Wz (N) in (13), yet the population prevalence remains
sensitive to the prior. For example, widening the prior on the deep-layer intercepts from N (0, 1) to
N (0, 22 ) lowers the estimated share of regular players holding wide-angle finishing from 68% to 56%
in 2015/16 and from 75% to 61% in 2021/22. For this reason, the main analysis keeps the N (0, 1)


                                                                                               49
prior (Section 3.3) and evaluates finishing through player-level contrasts rather than population
prevalences (Section 6).


C     Computation
Each player’s marginal likelihood (8) sums over 256 attribute profiles. We evaluate the sum exactly
by factorizing it, reducing the gradient cost to roughly that of logistic regression. Besides the
factorized likelihood behind Section 3.3, this section lists the model’s quantities and priors, gives
the sampler, its starting values, and the convergence of every fit to real data, and shows how the
attribute probabilities are computed from the draws. It also shows where position enters the model,
compares the cost with full enumeration, and describes the software and the automated tests.

C.1    Model quantities and priors
Table C.1 lists every quantity of the Spatial Deep Cognitive Diagnostic Model (SDCDM) together
with its prior distribution. We place half-normal priors on the positive loadings and lifts (ηk1 , τk ,
and βz ) to fix what each attribute represents. Team, opponent, and goalkeeper effects are specified
as centered random effects, and the spatial fields share common priors for their amplitude and
length-scale parameters. Because most teams field one goalkeeper for most of a season, the split
between a team’s defensive effect δo and its goalkeeper’s effect κh rests on these priors. None of the
player-level quantities in the paper depends on that split. The game-state terms ξg,z are shared by
all players, which treats the tactical response to the scoreline as a team-level effect.
    For the spatial fields, we selected the basis dimensions by leave-one-player-out cross-validation on
the 2021/22 English Premier League data (Vehtari et al., 2017). Between the two best-performing
sizes, we adopted the smaller configuration in Table C.1. The larger configuration (34 by 18 basis
functions for the count fields and 36 by 20 for conversion) improves expected log predictive density
by only 2.0 ± 2.7, less than one standard error. Section E.7 compares every basis size.
    For the deep layer, placing an N (0, 1) prior on the intercepts keeps the share of players holding
each attribute away from zero and one. Near those boundaries, a rare finishing attribute with a
large lift and a common attribute with a small lift fit the observed goals equally well. A wider
N (0, 22 ) prior raises leave-one-player-out predictive density on single seasons, by +2.1 ± 1.0 in
2015/16 and +6.0 ± 1.8 in 2021/22. However, under that wider prior, the sampler chains split
between two explanations of wide-angle finishing in the pooled two-season fit. We therefore keep
N (0, 1) for the main analysis, and Section E.7 reports the wider prior as a sensitivity analysis.

C.2    The factorized likelihood
The count and conversion blocks depend on separate subsets of fine attributes and connect only
through the meta-attributes. Using one identity per block, we accumulate shot-level quantities in
one pass over the data and combine profiles only at the player level.
    For the count block, write Λitgcu (S) = Λitgcu (0) exp{ k τk qkS (z(c), u)Sk }, where Λitgcu (0) is the
                                                           ∑︁

intensity (3) for a player without style attributes. Style lifts depend on a bin only through its
                                                                                                (z,u)
zone and mode. Let Kik count player i’s shots in bins activating attribute k, and let Λi (0) =




                                                    50
Table C.1: Model quantities and their priors. N + is the half-normal distribution and LN the log-normal
distribution, each written with the parameters of the normal distribution it transforms. Team, opponent, and
goalkeeper effects sum to zero.

Quantity   Meaning                                 Prior
Deep layer
πw         Meta-attribute pattern probabilities    Logits N (0, 1.52 )
ηk0        Intercepts of the fine attributes       N (0, 1)
ηk1        Loadings of the fine attributes on      N + (0, 22 )
           their parent
Counts
αu         Mode intercepts                         N (·, 22 ), centered at the
                                                   mode’s observed log rate
ϑu         Geometry coefficients of mode u         N (0, 1)
Zu         Symmetric fields, 30 by 16 basis        Amplitude         N + (0, 0.52 );
           functions                               length-scale LN(log 8 m, 0.52 )
τk         Style lifts                             N + (0, 1)
ψt         Team effects                            Normal, SD N + (0, 0.32 )
ξg,z       Game-state effects by zone              N (0, 0.52 )
ρP,z       Position offsets by zone                N (0, 1)
νP         Side-by-foot effects by position        N (0, 0.52 )
ϱ          Frailty shape                           LN(log 5, 1)
Conversion
α0         Intercept                               N (−2.3, 1)
ϑ0         Geometry coefficients                   N (0, 1)
Z0         Symmetric field, 32 by 18 basis func-   As for Zu
           tions
εu,z       Weak-foot and header offsets by         N (0, 1)
           zone
γ          Covariate coefficients (standard-       N (0, 0.52 )
           ized)
δo , κh    Opponent and goalkeeper effects         Normal, SDs N + (0, 0.32 )
βz         Finishing lifts                         N + (0, 0.52 )
Pooled providers
∆z,u       Offsets by zone and mode for each       N (0, 1)
           added provider, in counts and in
           conversion




                                                      51
         c:z(c)=z Λitgcu (0) be the attribute-free expected shot count in zone z and mode u. Then
∑︁      ∑︁
  t,g

                                                                                                 5
                             Nitgcu log Λitgcu (S) =             Nitgcu log Λitgcu (0) +
                    ∑︂                                  ∑︂                                      ∑︂
                                                                                                      τk Sk Kik ,
                   t,g,c,u                             t,g,c,u                                  k=1
                                                                                       5
                                                                                   {︂ ∑︂                   }︂
                                                                 (z,u)
                                           Λi (S) =            Λi        (0) exp           τk qkS (z, u)Sk .
                                                       ∑︂

                                                       (z,u)                        k=1

The negative multinomial likelihood (4) for each of the 32 style profiles therefore needs only the
                                                (z,u)
player’s total Ni , the eight zone–mode totals Λi (0), and the five counts Kik .
   For conversion, each footed shot activates only its zone’s finishing attribute, so Lconv
                                                                                        i   (F) =
Li (0) 3z=1 eFz Diz , where
 conv    ∏︁

                                                  [︂                                                            }︁]︂
                  Diz =                               Ym βz − log 1 + eχm +βz + log 1 + eχm
                                      ∑︂                                 {︁                }︁      {︁

                             m∈Mi : z(m)=z, u(m)̸=3

is the log-likelihood gain on player i’s footed shots from zone z when that attribute is held, and χm
is the log-odds of shot m without finishing attributes. With ϖ5+z (w) = Pr(Fz = 1 | w), the weights
are Pr(F | w) = z ϖ5+z (w)Fz {1 − ϖ5+z (w)}1−Fz , and summing over F yields the closed form (10)
                   ∏︁

of the main text.
    A player’s likelihood then sums the product of a 32-term style sum and (10) over the four
meta-attribute patterns, evaluated on the log scale. Each gradient therefore needs one pass over the
shots plus 32 × 4 terms per player. Those same terms yield each player’s posterior probabilities
for every pattern and fine attribute at each draw. In double precision, the factorized log density
matches full 256-profile enumeration to 1.8 × 10−16 .

C.3          Sampler and convergence
We sample from the posterior using the No-U-Turn sampler (Hoffman and Gelman, 2014) in
NumPyro (Phan et al., 2019). By default, each fit runs four vectorized double-precision chains on
one NVIDIA L40S GPU, with 1,000 warm-up iterations, target acceptance rate 0.85, and maximum
tree depth 8. The mass matrix is dense in two blocks and diagonal elsewhere. Because finishing lifts
trade off against prevalences, the first block groups the conversion intercept, geometry coefficients,
mode offsets, and finishing lifts with the deep-layer intercepts, loadings, and pattern logits. The
second block holds the count intercepts, geometry coefficients, position and side effects, style lifts,
and frailty shape. Provider offsets join their layer’s block. On data simulated under the 2015/16
Premier League design, one dense matrix over all parameters cannot be estimated from warm-up,
and the chains fail to mix (maximum R   ˆ︁ of 2.03). In contrast, the two blocks reach 862 bulk effective
draws per hour. A higher depth cap only adds time because every trajectory turns back at depth 8
(255 leapfrog steps). A repeated fit to simulated data reaches the same posterior in 10.0 minutes on
the GPU and 90.1 minutes on four CPU cores. The main 2021/22 fit draws 4 × 4,000 samples in 92
minutes.
    Each chain starts every parameter at the median of 15 draws from its prior, generated with
the chain’s own random key, so the four chains begin at nearby but distinct points. The 1,000
warm-up iterations adapt the step size by dual averaging toward the target acceptance rate and
estimate the two dense blocks and the diagonal of the mass matrix. The sampler operates on an


                                                                 52
Table C.2: Convergence of the SDCDM’s fits to real data: the largest rank-normalized R    ˆ︁ and the smallest
bulk effective sample size (ESS) over all parameters, from four chains. No fit has a divergent transition.

Data set                                       Max R
                                                   ˆ︁     Min bulk ESS
Premier League 2021/22                           1.002           5,782
Men’s leagues 2015/16                            1.009             618
Men’s leagues 2017/18                            1.003           1,412
Men’s leagues 2015/16 and 2017/18, pooled        1.003           1,267
Women’s leagues 2023/24                          1.002           1,927
FA WSL, four seasons pooled                      1.002           2,591
Bundesliga 2023/24 (Impect)                      1.008           1,017
Leverkusen 2023/24 (StatsBomb)                   1.002           3,126


unconstrained scale, with the lifts, loadings, standard deviations, amplitudes, length-scales, and
frailty shape sampled on the log scale. The team, opponent, and goalkeeper effects are sampled
as standard normal variables, centered to sum to zero and scaled by their standard deviations.
Likewise, the field weights ζu,j1 ,j2 are standard normal variables scaled as in (7). This non-centered
form avoids the funnel-shaped posterior that a centered form produces when an effect is only weakly
determined by the data.
    Every fit to real data in the paper meets rank-normalized R       ˆ︁ ≤ 1.01, bulk and tail effective
sample sizes of at least 400 (Vehtari et al., 2021), and no divergent transitions. The only exceptions
are the two specifications in which position enters the distribution of the meta-attributes, which are
not identified (Section C.5). Table C.2 gives the convergence diagnostics of the SDCDM’s fits. The
main 2021/22 fit has E-BFMI of at least 0.89, and the fit to the pooled men’s seasons draws 4 × 8,000
samples in 17.3 hours. In addition, the fits that start the WSL forward hold-outs (Section F.2)
reach R ˆ︁ of at most 1.010 and bulk effective sample sizes of at least 1,303.
    To inspect mixing beyond these summary diagnostics, Figure C.1 shows the 2021/22 SDCDM
chains and compares convergence across the models on the same data. In panel (a), the four chains
overlap from the first draw after warm-up. This agreement holds for the style lift of aerial threat,
the finishing lift of central finishing, the deep loading of central finishing, and the frailty shape. It
also appears for the two worst of the fit’s 2,215 sampled parameters, namely the standard deviation
of the opponent effects and a coefficient of a count field. The opponent-effect standard deviation has
the smallest bulk effective sample size (5,782 of 16,000 draws), whereas the count-field coefficient
has the largest R ˆ︁ (1.002).
    In panel (b), over every sampled parameter, the SDCDM’s slowest parameter reaches 0.36
effective draws per draw in bulk and 0.33 in the tails. The other discrete models mix about as well
per draw in bulk, with 0.36 for the conversion-only model, 0.37 for the shared-attribute model, and
0.31 for the saturated model. However, the conversion-only model’s finishing lifts have the smallest
tail ESS of any fit, 0.20 per draw, even at a target acceptance rate of 0.99. The conversion-only and
saturated fits use 1,000 draws per chain and have the largest R,   ˆ︁ 1.009 and 1.008, still below 1.01.
In contrast, the continuous joint model samples 3,960 player effects (6,158 parameters in all) and
mixes more slowly per draw. Its slowest parameters, the scales of the finishing effects, reach 0.21
to 0.25 effective draws per draw. We run it with chains twice as long, 4 × 8,000 draws, and every
parameter meets the criteria (R    ˆ︁ of at most 1.001). With its attributes summed out exactly, the
SDCDM mixes as well per draw as the simpler discrete models despite its richer structure, whereas


                                                     53
the continuous counterpart, which samples its player effects, mixes more slowly.
    The comparison models meet the same criteria beyond the 2021/22 season, with a largest R          ˆ︁
of 1.006 and a smallest bulk effective sample size of 589 on the 2015/16 men’s leagues. For the
conversion-only model, we set the target acceptance rate to 0.95 in 2015/16, and to 0.99 in 2021/22
and on the 2023/24 German Bundesliga. We run the continuous joint model with longer chains
of 4 × 8,000 draws in 2015/16 and 2021/22, and 4 × 16,000 draws on the women’s leagues. The
three-level extension of Section E.7 uses 2,000 warm-up iterations and 4 × 16,000 draws on the
pooled men’s seasons, with R  ˆ︁ of 1.0016. Across the sensitivity paths and ablations, R ˆ︁ is at most
1.003. The five cross-validation folds of the shot-level benchmark reach R   ˆ︁ of at most 1.010, with
bulk effective sample sizes of at least 1,141. All 25 count-model fits of Section E.3 also meet these
criteria.

C.4    Profile probabilities and Monte Carlo error
Because the sampler sums out the latent profiles, we evaluate player-level attribute probabilities
conditionally at each draw Θ. The conditional posterior of player i’s meta-attribute pattern w and
style profile S is proportional to πw Pr(S | w) Lcount
                                                   i   (S) times the finishing sum (10) for w across
the 4 × 32 = 128 combinations. Given w, the finishing attributes are conditionally independent,
with Pr(Fiz = 1 | w, Ni , Yi , Θ) = ϖ5+z (w) eDiz /{1 − ϖ5+z (w) + ϖ5+z (w) eDiz }, and summing over
the patterns gives (11).
    The attribute probabilities reported in the paper average these conditional probabilities over 200
evenly spaced draws. Let W (d) denote the conditional probability at draw d, and let W denote the
posterior probability. By the law of total variance, an attribute sampled at each draw has variance
W (1 − W ) = E{W (d) (1 − W (d) )} + Var(W (d) ). Averaging the W (d) has variance Var(W (d) ) per
draw, which is never larger.
    For the 2021/22 Premier League fit, Table C.3 compares the two estimators over the 200 draws
across the 326 player-seasons with at least 900 minutes. Compared with one sampled profile per draw,
averaging conditional probabilities lowers the median standard error for the finishing attributes from
0.0345 to 0.0148. For the style attributes, the median falls from 0.0196 to 0.0043. Successive retained
draws are nearly uncorrelated, with median lag-1 autocorrelations of the conditional probabilities
between −0.043 and −0.014, so the standard errors that treat them as independent are accurate.
    We compute expected counts and expected goals by averaging over the same conditional profile
distribution at each draw, with the frailty at its conditional mean (ϱ + Ni )/{ϱ + Λi (S)}. For
the posterior predictive checks (Section E.2), we instead draw a style profile from its conditional
distribution, a frailty from Gamma{ϱ + Ni , ϱ + Λi (S)}, and then Poisson counts in every bin.

C.5    Where position enters the model
Position can enter the model through the count offsets ρP,z and the meta-attribute distribution
(Table C.4). When pattern probabilities vary by position, a position’s zone mix is explained equally
well by its count offsets or by placing most of its players in one pattern, so the chains split between
the two. On the 2015/16 Premier League, two chains assigned perimeter threat to 93% of wide
players and the other two to 11%, at the same log-likelihood. With one offset per position across all
zones, perimeter threat describes wide players and forwards in one chain (loading 5.0 on wide-box
shooting) and central midfielders in the other three (5.6 on long-range shooting). Shared pattern



                                                  54
        a Traces of the SDCDM fit to the 2021/22 Premier League

          Chain 1       Chain 2        Chain 3        Chain 4        every fourth draw shown

                Style lift τ, aerial threat                     Finishing lift β, central                     Loading of central finishing
                R-hat 1.000 · bulk ESS 32,195                   R-hat 1.000 · bulk ESS 9,477                  R-hat 1.000 · bulk ESS 16,574
         2.25
                                                          1                                               6
            2
                                                         0.5                                              3
         1.75
                                                          0                                               0
                Frailty shape ϱ                                 Opponent SD: smallest bulk ESS                Count-field coefficient: largest R-hat
                R-hat 1.000 · bulk ESS 25,008                   R-hat 1.001 · bulk ESS 5,782                  R-hat 1.002 · bulk ESS 40,687
                                                         0.3
                                                                                                          2
           12
                                                         0.2
                                                                                                          0
            8                                            0.1
                                                                                                         −2
                                                          0
                0              2,000             4,000          0             2,000            4,000          0              2,000              4,000
                                                                     Draw after warm-up

        b Every sampled parameter of the SDCDM and the comparison models
          Worst parameter (each model's marker)          1st to 99th percentile of the parameters

          Median                                         Criterion: R-hat below 1.01, at least 400 effective draws

         SDCDM
         4 × 4,000 draws · 2,215 parameters
         Conversion-only
         4 × 1,000 draws · 670 parameters
         Shared-attribute
         4 × 4,000 draws · 2,209 parameters
         Saturated
         4 × 1,000 draws · 2,452 parameters
         Continuous joint
         4 × 8,000 draws · 6,158 parameters

                                              1.000      1.005        1.010 0.01         0.1         1            0.01       0.1          1
                                              Rank-normalized R-hat                Bulk ESS per draw                     Tail ESS per draw


Figure C.1: Convergence of the 2021/22 fits. (a) Traces of six parameters of the SDCDM fit, plotting
every fourth draw from four chains (colors) of 4,000 draws after 1,000 warm-up iterations. These traces show
the style lift of aerial threat, the finishing lift of central finishing, the deep loading of central finishing, and
the frailty shape. They also include the two worst of the 2,215 sampled parameters, namely the standard
deviation of the opponent effects (smallest bulk ESS) and a coefficient of a count field (largest R).  ˆ︁ Each title
gives the parameter’s R and bulk ESS. (b) Convergence diagnostics over every sampled parameter of the
                          ˆ︁
SDCDM and its four comparison models on the same data, reporting rank-normalized split R           ˆ︁ alongside bulk
and tail ESS per draw. For each model, the plot gives the 1st to 99th percentile over the parameters (line),
the median (dot), and the worst parameter (each model’s marker). Dashed lines mark the criteria of R         ˆ︁ below
1.01 and 400 effective draws, with the latter expressed as a share of each fit’s draws. No fit has a divergent
transition. Per draw, the SDCDM’s chains mix as well as those of the simpler discrete models, whereas the
continuous joint model’s slowest parameters mix more slowly.




                                                                            55
Table C.3: Monte Carlo standard errors of the posterior attribute probabilities of the 326 player-seasons
with at least 900 minutes in the 2021/22 Premier League, over the 200 evenly spaced draws behind the
reported probabilities. Medians and maxima are taken over players and the attributes of each group; the
ratio is the median, over the same pairs, of the sampled profiles’ standard error over that of the averaged
conditional probabilities.

                                   Style   Finishing     Meta-attributes
Player–attribute pairs             1,630           978                   652
Averaged conditional probabilities
  Median standard error 0.0043                0.0148                0.0032
  Largest standard error 0.0213               0.0198                0.0169
One sampled profile per draw
 Median standard error 0.0196                 0.0345                0.0184
 Largest standard error 0.0354                0.0354                0.0354
Median ratio                         5.1           2.3                   5.6

Table C.4: Where position enters the model, 2015/16 Premier League, four chains of 1,000 draws. The
cross-chain gap is the largest between-chain difference in a player’s posterior meta-attribute probability.
Within a chain, the log-likelihood has a draw-to-draw standard deviation of about 13.

Count offsets        Pattern probabilities Max R
                                               ˆ︁ Min bulk / tail ESS Cross-chain gap Mean log-likelihood by chain

By position and zone By position            1.73               6 / 109           0.99 −108,343, −108,346, −108,346, −108,344
By position          By position            1.53                7 / 27           0.99 −108,382, −108,400, −108,383, −108,383
By position and zone Shared                1.009         1,163 / 1,401           0.05 −108,410 in all four



probabilities, as in Section 3.2, leave each position’s typical shot geography to the count offsets, and
the attributes describe how a player departs from it.

C.6      Cost against full enumeration
Simulation 4 times one gradient for the factorized likelihood against full 256-profile enumeration on
synthetic leagues of 88 to 22,528 players (Figure C.2). Factorization divides gradient time by 1.1
to 3.8 on the GPU and 2.2 to 7.8 on the CPU, where its time grows nearly linearly in shot count,
with a log–log slope of 0.89 against 0.90 for the operation count. Enlarging the spatial basis from
40 to 2,304 functions raises factorized GPU time at 58,000 shots from 1.6 to 5.3 ms, whereas full
enumeration barely changes because its 256-profile sum dominates. On the real data, factorization
and GPU gains compound, reducing runtime from 154 to 2.69 hours per 400 effective draws for the
pooled men’s seasons.

C.7      Software and tests
The computations use Python 3.12 with JAX 0.12, NumPyro 0.22, NumPy 2.5, and SciPy 1.18, and
Hydra 1.3 manages the configurations. The figures are drawn in R 4.5 with ggplot2 4.0. Every run
stores its configuration, including its random seed, and every fit stores its posterior draws, from
which every posterior summary in the paper is computed.
    To guard against implementation errors, the code is checked by 258 automated tests. Likelihood
tests verify that the factorized log density and its gradient agree with direct enumeration of the 256

                                                             56
                    GPU, factorized      GPU, enumerated         CPU, factorized          CPU, enumerated

  a Synthetic leagues                                            b The real fits
                    1,000                      CPU, enumerated   WSL 2018/19
  ms per gradient




                      300                                        2,670 shots
                                               CPU, factorized   Premier League 2021/22
                      100
                                               GPU, enumerated   8,658 shots
                       30
                                                                 Men's leagues 2015/16
                       10                      GPU, factorized   36,165 shots
                        3                                        Men's 2015/16 and 2017/18
                        1                                        76,301 shots

                        1,000 10,000 100,000                                                    0.1 0.3     1   3   10   30   100
                      Shots in the synthetic league                                              Hours per 400 effective draws


Figure C.2: Cost of the factorized likelihood against full 256-profile enumeration in double precision on one
NVIDIA L40S GPU and four CPU cores. (a) Median time for one gradient over 30 evaluations on synthetic
leagues. (b) Hours per 400 effective draws for one chain on the real data, from each fit’s leapfrog steps and
effective sample size per draw.


profiles under several model structures, and that pooled seasons share one profile and one frailty
per player. Attribute-map and spatial-basis tests check the activation table, headers activating
no finishing attribute, the structural condition of the deep layer, the zone rule on cell edges, the
left–right symmetry of the basis, its approximation of the symmetrized Matérn-3/2 kernel, and a
spectral density that integrates to the field’s variance. Sampler and diagnostic tests confirm that
every mass-matrix option runs, and that the R ˆ︁ diagnostics accept independent chains while rejecting
a shifted chain and a wider one. Posterior summary and prediction tests verify that interval bounds
are the 2.5% and 97.5% quantiles, that averaged conditional probabilities never carry the larger
Monte Carlo error, and that replicated seasons reproduce the posterior mean and spread. A final
test runs an end-to-end fit to simulated data that writes every output. Together, these tests verify
that the code computes the quantities the model defines, whereas the posterior predictive checks of
Section E.2 assess how well the model fits the data.


D                    Simulation studies
This section completes Section 5 with the designs, full results, and convergence diagnostics of the
simulation studies. It presents Simulations 1 and 2 and the prevalence analysis with Figure D.1,
followed by Simulations 3 and 5 in full and an evaluation of accuracy by shot volume. Simulation 4,
the timing study, appears with the computation in Section C.6.

D.1                    Designs
Simulations 1, 2, 3, and 5 evaluate the finite-sample performance of the Spatial Deep Cognitive
Diagnostic Model (SDCDM) on the 2015/16 season design. Every study preserves the observed
match schedules, player minutes, positions, and game-state exposures, so that shot sparsity and
exposure imbalance match those of real play. Both the data-generating process and the fitted model
use 10 by 6 basis functions for the count fields and 12 by 8 for the conversion field. All fits use the
priors of Table C.1.

                                                                       57
Simulation 1. This study evaluates parameter and attribute recovery on the four-league 2015/16
design with 2,311 players. We simulate 50 independent replicates at each of three finishing-lift
scales, β = 0.15, 0.27, and 0.50, representing weak, empirical, and larger conversion effects, for 150
simulated data sets in total. Across the three pitch zones, the true finishing lifts run from 0.8β to
1.2β. The style parameters are calibrated so that expected shot totals match the 2015/16 data by
mode, and by position and zone, with style-lift scale τ = 0.7 and frailty shape ϱ = 5. Each replicate
is fitted using four NUTS chains of 1,000 warm-up and 4,000 sampling draws. The simulation seed
of each replicate is 100 times its number and its sampler seed the number itself, so no two replicates
share a random stream. For each replicate, we compute a Bayes ceiling by evaluating every player’s
posterior attribute probabilities at the true data-generating parameters. Comparing the area under
the receiver operating characteristic curve (AUC) of the fitted posteriors with this ceiling separates
parameter estimation error from the irreducible sampling variation of finite shot and goal counts.

Simulations 2 and 3. Both studies use the 2015/16 Premier League design of 380 matches at
β = 0.27, with finishing lifts from 0.8β to 1.2β, 50 replicates per cell, and the sampler of Simulation 1.
Within each replicate, all models are fitted to the same data set. The extra settings draw from a
separate random stream, so that at their default values the simulator reproduces the Simulation 1
data seed for seed.
    Simulation 2 evaluates when modeling informative shot selection improves finishing classification
across six cells. The design crosses the deep-layer loading of each finishing attribute on its parent (0,
1, or 2, where 0 makes finishing independent of shooting style) with the style-lift scale τ ∈ {0.35, 0.7}.
Larger values of τ separate shot rates more sharply across zones and modes. On every simulated data
set, we fit four models, giving 1,200 runs in total, with each comparator dropping one component of
the SDCDM. The conversion-only model (12) drops the shot-count likelihood and treats shot totals
as fixed. The shared-attribute model drops the separate finishing attributes, so that each zone’s
style attribute also governs that zone’s finishing lift. The population logistic expected-goals model
(logistic xG) ignores who takes the shot and scores each player by the player’s standardized goals
above expectation. In the latent-class models, each player is scored by the posterior probability of
each finishing attribute, and classification is the mean AUC over shooters, attributes, and replicates.
Simulation 3 adds two models and five scenarios, which we describe with its results in Section D.3.

D.2    Recovery, shot choice, and prevalence
Figure D.1 shows the results of every study. Across the 150 replicates of Simulation 1, the fitted
SDCDM stays close to the Bayes ceiling on every group of attributes (Figure D.1(a), which pools
the three effect sizes). On the five shooting-style attributes and two meta-attributes, posterior
classification attains AUCs of 0.70 to 0.78 across attributes and effect sizes, coming within 0.002 to
0.007 of the Bayes ceiling. Because shot counts accumulate across every minute played, estimating
the structural parameters introduces very little error compared with an oracle evaluated at the
true parameters. On the three finishing attributes, the fitted SDCDM achieves AUCs of 0.595 to
0.630 across the three effect sizes, against Bayes ceilings of 0.615 to 0.634, staying within 0.004
to 0.020 of the ceiling. The ceiling itself is low, however, at only about 0.62 even under the true
parameters. Over a single season, the binomial variation of a few dozen shots per player leaves
finishers and non-finishers overlapping substantially, which limits how sharply any estimator can
separate them. Nominal 95% credible intervals cover the truth in 93% to 100% of replicates for every
tracked structural parameter at all three effect sizes, except the conversion intercept at β = 0.15,

                                                   58
where coverage is 86%. The intervals cover the finishing lifts in 97% to 99% of replicates and the
style lifts in 95%.
    In Simulation 2, modeling shot choice offers no advantage for classifying finishers when finishing
is unrelated to shooting style (Figure D.1(b)). At a deep loading of 0, the SDCDM attains an
AUC of 0.539 against 0.544 for the conversion-only model at τ = 0.35, and 0.525 against 0.538 at
τ = 0.7. Without a shared parent linking style and finishing, shot counts contain no information
about conversion, and estimating the extra deep-layer parameters incurs a small finite-sample loss.
Once a link is present, however, the SDCDM outperforms the conversion-only model, and its gain
grows with both the deep-layer loading and the style-lift scale. At a deep loading of 1, the SDCDM
reaches an AUC of 0.552 against 0.540 for conversion-only when τ = 0.35, and 0.574 against 0.536
when τ = 0.7. At a deep loading of 2, the margin widens to 0.566 against 0.535 at τ = 0.35, and to
0.607 against 0.532 at τ = 0.7.
    This progression follows directly from the mixture identity (13). Whenever a style attribute
and a finishing attribute share a parent meta-attribute, a player’s shot counts shift the conditional
weight Wz (N) = Pr(Fz = 1 | N) before goals are evaluated. With larger style lifts (τ = 0.7),
shot counts separate the style attributes and their parent meta-attributes more accurately, while
a stronger deep loading links those meta-attributes more closely to the finishing layer. Because
the conversion-only model omits the count likelihood, it assigns a common weight to all players,
so its AUC remains between 0.532 and 0.544 across every cell. Across all six cells, the logistic xG
model tracks the conversion-only model closely, with AUCs between 0.533 and 0.543, confirming
that goals-above-expectation scores use only goal outcomes and cannot draw on informative shot
selection. Once the style–finishing link is nonzero, the shared-attribute model improves with it,
attaining AUCs from 0.534 to 0.589 and placing between conversion-only and the SDCDM in three
of the four linked cells. In the fourth cell, at deep loading 1 with τ = 0.35, its AUC of 0.534 falls
below those of the conversion-only model (0.540) and the logistic xG model (0.539). Tying shot
counts and conversion to a single attribute allows shot volume to inform finishing classification, yet
forcing the two attributes to coincide reduces accuracy whenever a player holds one without the
other.
    Although modeling informative shot selection improves player-level classification, no model
recovers the population prevalence of finishing ability from a single season (Figure D.1(d)). Measured
by the root mean squared bias of the estimated finishing prevalences, the SDCDM incurs larger
errors than the simpler alternatives. In Simulation 3, its root mean squared bias ranges from 0.100
to 0.108 across the four non-reversed scenarios and rises to 0.212 under negative association. Over
the same scenarios, the root mean squared bias is 0.051 to 0.061 for the conversion-only model and
0.014 for the saturated model. In Simulation 2, the corresponding values span 0.140 to 0.351 for
the SDCDM and 0.049 to 0.229 for the conversion-only model, declining for every model as the
deep-layer loading strengthens.
    Examining the estimated prevalences directly explains why the simpler models show smaller
errors on this metric. The simulated truths are 0.269, 0.372, and 0.475 in Simulation 2, and 0.398
under negative association and 0.513 otherwise in Simulation 3. For every simulated truth, each
model’s estimate stays close to the prevalence implied by its own prior. The conversion-only model
produces estimates between 0.490 and 0.502, and the saturated model yields 0.500. In contrast, the
SDCDM yields estimates between 0.599 and 0.622. Combining N (0, 1) deep-layer intercepts with
positive loadings places its prior mean near 0.6, the same region as the real-data estimates of 0.57
to 0.73 (Section 6). Differences in prevalence error across models therefore reflect how close each


                                                 59
 a Recovery (Simulation 1)                                                                             b What shot choice adds (Simulation 2)
 Meta-attributes                       Box threat                                                                                 Style lift τ = 0.35           Style lift τ = 0.7
                                       Perimeter threat
                                                                                                                                                                                             SDCDM
 Style attributes                      Central-box shooting                                                            0.60




                                                                                                       Finishing AUC
                                       Wide-box shooting                                                                                                                                     Shared-attribute
                                       Long-range shooting
                                       Aerial threat
                                       Two-footed shooting                                                             0.55
                                                                                                                                                                                             Conversion-only,
 Finishing attributes Central finishing                                                                                                                                                      logistic xG
                      Wide-angle finishing
                      Long-range finishing                                                                             0.50
                 SDCDM                                        0.5        0.6         0.7         0.8                                 0       1        2            0       1        2
                 Bayes ceiling                                                 AUC                                            Deep loading of finishing on its parent

 c Truths outside the model (Simulation 3)
                          SDCDM          Shared-attribute     Saturated         Continuous joint        Conversion-only                      Logistic xG
                 0.65
 Finishing AUC




                 0.60
                 0.55
                 0.50    chance
                 0.45
                 0.40
                                 Continuous        Overdispersion,              Selection on            Drifting traits,                         Drifting traits,                        Negative
                                   traits            team fields               chance quality          pooled seasons                            later season                           association

 d Prevalence (Simulations 2 and 3)                                                                    e More seasons (Simulation 5)
                                                                                                                          Finishing AUC                                    Finishing prevalence
             Simulated truth          SDCDM         Conversion-only            Saturated
       Simulation 2 Deep loading 0                τ = 0.35                                             0.700                                         β = 0.50
                                                    τ = 0.7                                                                                                         0.60                             β = 0.27
                                 Deep loading 1   τ = 0.35                                             0.675                                                                                         β = 0.50
                                                    τ = 0.7                                                                                          β = 0.27
                                 Deep loading 2   τ = 0.35                                             0.650                                                        0.55
                                                    τ = 0.7
                                                                                                                                                                               truth 0.513
       Simulation 3 Negative association                                                               0.625                                         Bayes
                    Other four scenarios                                                                                                             ceiling
                                                                                                                                                                    0.50
                                                                                                       0.600
                                                               0.3       0.4       0.5     0.6                                1          2       3                             1        2        3
                                                                    Finishing prevalence                                          Seasons                                          Seasons


Figure D.1: Simulation results. (a) Simulation 1: posterior AUC of each attribute under the fitted SDCDM
(dots, in the attribute’s color) and at the true parameters, giving the Bayes ceiling (ticks). Results pool
the 150 replicates of the design of the 2015/16 men’s leagues across the finishing lifts β = 0.15, 0.27, and
0.50. (b) Simulation 2: finishing AUC, averaged over the three finishing attributes and 50 replicates, by the
deep loading of finishing on its parent and the style-lift scale τ . (c) Simulation 3: the same AUC under five
departures from the model. Under drifting traits, three models are fitted both to the pooled seasons and to
the later season alone. (d) Finishing prevalence estimated by the SDCDM, the conversion-only model, and
the saturated model against the simulated prevalence (ticks). Results are shown for each cell of Simulation 2
and, in Simulation 3, for negative association and for the other four scenarios together. (e) Simulation 5:
finishing AUC over one to three seasons of the same players at β = 0.27 and 0.50, shaded up to the Bayes
ceiling (dashed). Panel (e) also shows the estimated finishing prevalence, averaged over the three finishing
attributes, against its true value of 0.513. Markers identify the models as keyed in (c) and (d), and bars
give 95% intervals for the means over replicates, most of them narrower than the markers. The SDCDM
stays close to the Bayes ceiling and classifies finishers best wherever style and finishing are positively linked,
whereas no model’s prevalence estimate moves with the truth.




                                                                                             60
model’s prior sits to the simulated truth, because none of the posteriors moves far from its prior.
    This behavior matches the mixture identity (13) and the finite-sample argument of Section 4.2,
because the likelihood is nearly flat in population prevalence when players take only a few dozen
shots. Proposition 2 characterizes the limit of a conversion-only estimator as the number of players
grows, and its selection bias is present at single-season shot counts (Figure B.1). With a few hundred
players who take a few dozen shots each, however, the posterior of the prevalence stays near its
prior, so that bias does not appear in these simulations. Section D.4 examines how far more seasons
move the estimates.

D.3    Truths outside the model
Simulation 3 tests the SDCDM and its competitors on data generated outside the model’s assump-
tions, using the 2015/16 Premier League design (380 matches, β = 0.27, and 50 replicates per
scenario). We fit six models across five misspecified scenarios, for 1,500 runs in total. To the four
models of Simulation 2, we add a saturated model with an unrestricted distribution over all 256
attribute profiles. We also add a continuous joint model with coupled Gaussian style and finishing
effects in each zone, scoring players by their continuous finishing effects. All six models are fitted on
the four single-season scenarios. On the two-season drift scenario, the SDCDM, the conversion-only
model, and the logistic xG model are each fitted both to the pooled seasons, as if traits were static,
and to the later season alone. The first four scenarios retain a positive relationship between style
and finishing, whereas the fifth reverses it.
• Continuous traits. Gaussian traits driven by the same two parents replace the binary attributes.
    Each Gaussian trait loads 0.7 on its parent, so two children of one parent correlate at 0.49. The
    binary truth for scoring marks the top share of players at each attribute’s prevalence.
• Overdispersion and team fields. Log-normal frailties replace the gamma frailty, matching it in
    mean and variance. Team-by-zone shifts in count log-rates, with standard deviation 0.25 and
    centered within each zone, alter shot rates across teams.
• Selection on chance quality. Players choose among candidate shots using a shot quality that the
    covariates do not record, so a shot’s outcome no longer depends on the player only through the
    finishing attributes, violating (M2) directly. Candidate shots arrive at twice the rate, each with
    a standard normal quality. A player keeps a candidate with probability σ(quality + threshold),
    with a threshold drawn for each player from N (0, 0.52 ). For kept shots, half the quality, centered
    on its mean, is added to the conversion log-odds.
• Drifting traits. A quarter of the players have their traits redrawn between two seasons, while
    frailties persist across both seasons. Scores are evaluated against the later season’s truth.
• Negative association. Finishing attributes have a deep intercept of 0.5 and a loading of −2.5,
    violating the positivity in Assumption (A1). Under this reversed hierarchy, a finishing attribute
    is held by 12% of players with its parent meta-attribute and by 62% of those without.
     Across all four scenarios with a positive style–finishing relationship, the SDCDM attains the
highest finishing classification AUC, ranging from 0.612 to 0.634 (Figure D.1(c)). The shared-
attribute model places second in the three single-season scenarios to which it is fitted, at 0.590
to 0.617. In contrast, every comparator without a positive hierarchical coupling stays near the
single-season conversion baseline. The conversion-only model attains AUCs of 0.521 to 0.546, and
the logistic xG model reaches 0.522 to 0.548. The saturated model scores 0.527 to 0.532, and the
continuous joint model reaches 0.523 to 0.543. The SDCDM therefore retains its classification
advantage when continuous traits are discretized or team-by-zone count shifts are omitted. The

                                                   61
same holds when unrecorded chance quality is absorbed into the finishing lifts or when two seasons
are pooled despite partial trait drift.
    Under negative association, however, the SDCDM falls below chance with an AUC of 0.436,
and the shared-attribute model drops further to 0.408. Models that place no positivity constraint
on the style–finishing relationship are unaffected, attaining AUCs of 0.545 for the conversion-only
model, 0.547 for the saturated model, and 0.529 for the continuous joint model. This reversal is the
direct cost of restricting the deep-layer loadings to be positive under Assumption (A1). Because
positive loadings raise a player’s posterior finishing probability whenever shot counts support the
corresponding meta-attribute, a truth in which frequent shooters convert at lower rates moves
the posterior probabilities in the wrong direction. We therefore check the SDCDM against an
unconstrained saturated model on three real data sets in Section E.7, and in none of them does a
negative association appear.

D.4    Shot volume and more seasons
Simulation 5 evaluates how much a player’s shooting record must grow before finishers separate
reliably. We follow the same players, with fixed traits, over one, two, or three seasons of the 2015/16
Premier League design at finishing lifts β = 0.27 and 0.50. With 50 replicates per cell and one
pooled fit of the SDCDM per data set, the study comprises 300 fits in total.
    Following the same players across additional seasons sharpens the classification of finishing
(Figure D.1(e); Figure D.2(b, c)). At β = 0.27, the finishing AUC rises from 0.618 with one season
to 0.665 with three, and at β = 0.50 it rises from 0.636 to 0.695. The Bayes ceiling rises with
the number of seasons as well, and in every cell the fitted SDCDM stays within 0.008 to 0.016 of
it. Shooting-style accuracy improves similarly, rising from 0.674 with one season to 0.767 with
three at β = 0.27 and to 0.768 at β = 0.50. The finishing lifts are overestimated at β = 0.27 and
underestimated at β = 0.50, and both biases shrink with each added season. From one season to
three, the 95% credible intervals for the finishing lifts narrow by about a quarter, with empirical
coverage of at least 0.97 in every cell.
    The estimated prevalence of finishing, in contrast, barely changes with additional seasons. For
every finishing attribute and in every cell, it lies between 0.570 and 0.616 against a true value of
0.513, with no trend in the number of seasons. With three seasons of the same players, as with
one season in Simulations 2 and 3, the posterior prevalence stays near 0.6, the value implied by the
deep layer’s prior. Additional seasons therefore sharpen the classification of which players hold a
finishing attribute without moving the estimated prevalence appreciably away from its prior. For
this reason, the real-data analysis in Section 6 evaluates finishing through player-level contrasts and
conditional shot swaps rather than population finishing shares.
    Within a single season, classification accuracy also varies strongly with player shot volume
(Figure D.2(a)). In Simulation 1, style-attribute classification improves steadily with shot volume,
reaching 0.83 to 0.90 in the top tenth of players, and the fitted SDCDM stays close to the Bayes
ceiling throughout. Finishing attributes remain near chance for most players and reach 0.60 to 0.61
only in the top tenth, below a Bayes ceiling of 0.65 to 0.67.

D.5    Convergence
A replicate converges when R  ˆ︁ < 1.01 and its bulk effective sample size is at least 400 (Vehtari
et al., 2021). In Simulation 1, the sampler achieves R
                                                     ˆ︁ < 1.01 in 90%, 94%, and 86% of replicates


                                                  62
 a Accuracy by shot volume (Simulation 1, β = 0.27)

        Fitted SDCDM                         Bayes ceiling

                      Meta-attributes                                        Style attributes                                       Finishing attributes
               1.0                                                                                      Two-footed
               0.9                                                                                      Aerial
    Accuracy




                                                              Perimeter                                 Wide box
               0.8                                                                                      Central box
                                                              Box                                                                                                    Long range
               0.7                                                                                      Long range                                                   Wide-angle
               0.6                                                                                                                                                   Central
               0.5
                         0       1       3    10    30 60                    0   1   3    10    30 60                               0   1   3       10    30 60
                                                    Shots in the season (median of each decile of shooters)

 b More seasons of the same players (Simulation 5, β = 0.27)                                                   c Finishing lifts (Simulation 5)
                     Style attributes                                    Finishing attributes
            1.0                                              3 seasons                                                       β = 0.27                β = 0.50
                                                             2 seasons




                                                                                                                Error of the lift
            0.9                                                                                                                             1.00          0.99         0.99
 Accuracy




                                                             1 season                                                                           0.99          0.99         0.97
            0.8                                                                                                                      0.4
                                                                                                   3 seasons
            0.7                                                                                                                      0.2
                                                                                                   2 seasons
                                                                                                   1 season
                                                                                                                                       0
            0.6                                                                                                                     −0.2
            0.5                                                                                                                     −0.4
                     0       1       3       10    30 60                 0   1   3   10    30 60                                                1            2            3
                         Shots in the first season (median of each decile)                                                                               Seasons


Figure D.2: Classification by shot volume and recovery of the finishing lifts. (a) Simulation 1, β = 0.27:
posterior classification accuracy of each attribute against the median shots in each decile of shooters, with
the Bayes ceiling dashed. (b) Simulation 5, β = 0.27: mean accuracy of the shooting-style and finishing
attributes after one, two, and three seasons, by first-season shots. (c) Simulation 5: bias of the finishing
lifts, with bars showing half the mean width of their 95% intervals and numbers giving empirical coverage.
Classification improves with shot volume and with each added season, and the bias and interval width of the
finishing lifts shrink as seasons are added.


at β = 0.15, 0.27, and 0.50, respectively. Across all three effect sizes, bulk effective sample sizes
reach at least 400 in 98% to 100% of replicates, with no divergent transitions, and the median
fit takes 3.4 to 3.6 hours. In Simulation 2, the SDCDM converges in 92% to 100% of each cell’s
replicates, the conversion-only model in 82% to 100%, and the shared-attribute model in all of them.
In Simulation 3, the SDCDM converges in 90% to 98% of replicates, the conversion-only model in
84% to 96%, and the shared-attribute, saturated, and continuous joint models in all of them. Across
Simulations 2 and 3, the conversion-only model is the only one with a divergent transition in more
than 4% of a cell’s replicates, up to 14%. The worst R    ˆ︁ in any cell is 1.02.
     In Simulation 5, fifteen data sets, including 13 with three seasons, need chains of 16,000 draws
to satisfy the convergence criteria, whereas the others use 4,000 draws. With those chain lengths,
all 300 fits meet the criteria, attaining Rˆ︁ ≤ 1.01, bulk and tail effective sample sizes of at least 400,
and no divergent transitions. Median fit times are 0.4, 0.5, and 0.6 hours for one, two, and three
seasons, respectively.




                                                                                          63
 a Lifts, Premier League 2021/22                                        b Deep-layer loadings
 Style attributes                                           Shot rate                                        Parent
   Central-box shooting                                     ×2.9                                             Box threat
   Wide-box shooting                                        ×3.3                                             Perimeter threat
   Long-range shooting                                      ×2.9                                             Perimeter threat
   Aerial threat                                            ×7.2                                             Box threat
   Two-footed shooting                                      ×2.3                                             Perimeter threat
 Finishing attributes                                       Goal odds
   Central finishing                                        ×1.4                                             Box threat
   Wide-angle finishing                                     ×1.2                                             Perimeter threat
   Long-range finishing                                     ×1.7                                             Perimeter threat
                           0     0.5     1      1.5    2                0   1   2    3     4       5     6
                                         Lift                               Loading on the parent

 c Finishing lifts of the main fits
 One season                        Central finishing            Wide-angle finishing           Long-range finishing
   Premier League 2021/22
   Men's leagues 2015/16
   Women's leagues 2023/24
   Bundesliga 2023/24 (Impect)
 Pooled seasons
   Men's 2015/16 and 2017/18
   FA WSL, four seasons
                                  0    0.25 0.5 0.75   1        0   0.25 0.5 0.75      1       0       0.25 0.5 0.75    1
                                                                Finishing lift β (log odds)


Figure E.1: Lifts and loadings (posterior means with 95% intervals). (a) The 2021/22 Premier League fit,
where a style lift τ multiplies the shot rate by eτ in bins that its attribute activates, and a finishing lift β
multiplies goal odds by eβ on footed shots from its zone. (b) Each fine attribute’s deep-layer loading on its
parent meta-attribute. (c) Finishing lifts across all main fits.


E     The 2021/22 Premier League fit
This section reports the details of the Spatial Deep Cognitive Diagnostic Model (SDCDM) fit to
the 2021/22 English Premier League analyzed in Section 6. We first present the fitted parameters,
posterior predictive checks, predictive benchmarks, and comparison models. We then detail the
player decompositions and shot swaps, the values of individual attributes and game states, and the
sensitivity analyses.

E.1    Parameters
Alongside the spatial fields in Figure 3, Figure E.1 shows the lifts and deep-layer loadings of the fit
in Section 6.1 and the finishing lifts of every main fit. The frailty shape is ϱ = 8.24 [6.06, 11.20].
Team effects have standard deviation 0.23 [0.15, 0.34], compared with 0.085 for opponents and 0.074
for goalkeepers. The finishing deep-layer intercepts retain posterior standard deviations of 0.95 to
1.08, matching the scale of their N (0, 1) prior.

E.2    Posterior predictive checks
Posterior expected goals from the SDCDM stay within 6.6 goals of the observed totals in every
zone and shooting mode. The largest gap occurs on wide strong-foot shots, with 96 goals observed
against 102.6 expected. The distribution of shots per player also matches the observed counts, with



                                                           64
  a Posterior predictive checks                                      b Held-out shot counts
                                                                                           ← SDCDM better
      90% predictive interval    Observed                            Shared-attribute
                                                                     Saturated
   Shots from each half                                      p       Continuous joint
    Left-footed, left half                                  0.19     No style attributes
    Left-footed, right half                                 0.69
    Right-footed, left half                                 0.40                      −1,000          −10     0        10   100
    Right-footed, right half                                0.64
   Header share                                                                                   Log predictive density,
    All shots                                               0.50                                  model minus SDCDM
    Central box                                             0.51
                                                                                                                  SDCDM better →
    Wide box                                                0.53     Shared-attribute
   Weak-foot share                                                   Saturated
    All footed shots                                        0.52     Continuous joint
    Central box                                             0.56     No style attributes
    Wide box                                                0.53
    Outside the box                                         0.45
                                                                                             −1          0         1        10
                                  −10   −5   0     5   10                                  Ranked probability score ×1,000,
                           Difference from the predictive mean (%)                             model minus SDCDM


Figure E.2: Count-layer checks for the 2021/22 Premier League. (a) Posterior predictive checks over
1,000 replicated seasons, showing the 90% predictive interval (bar) and observed value (dot) as percentage
differences from the predictive mean alongside posterior predictive p-values. (b) Held-out shot counts under
match-grouped five-fold cross-validation, showing each count model’s log predictive density and mean ranked
probability score minus the SDCDM values (−46,196.5 and 0.41907), ±1 standard error.


55 players taking no shots compared with 52.7 expected. In sample, the fitted goal probabilities are
well calibrated, yielding an expected calibration error of 0.0051.
    To check whether the fitted model reproduces the geometry of league shooting, we replicate the
2021/22 season once for each of 1,000 posterior draws. In each replicate, every player keeps their
observed position, preferred foot, and minutes by team and game state. We draw each player’s style
profile and frailty from the posterior and simulate Poisson shot counts placed at cell centers in every
bin. We evaluate 31 summaries covering the deciles of shot distance and goal-mouth angle, shots
from each half of the pitch by the shooter’s foot, and the shares of headers and weak-foot shots.
All 31 observed values fall inside their 90% predictive intervals, with posterior predictive p-values
(the probability that a replicated summary exceeds the observed one, plus half the probability that
the two are equal) between 0.11 and 0.74 (Figure E.2(a)). Among the ten shot-distance deciles,
the largest gap lies 13.0 to 14.5 meters from goal, with an observed share of 0.0903 against 0.0856
predicted.

E.3      Predictive benchmarks
Modeling informative shot selection does not degrade held-out conversion predictions at the shot
level (Figure E.3(a) and Table 3). Our comparators include the best of several logistic regressions,
XGBoost (Chen and Guestrin, 2016), two Bayesian conversion models that take the shots as given,
and the providers’ own expected goals. On all 8,694 open-play shots of 2021/22, held-out logistic
log loss falls from 0.3034 with distance only to 0.2904 with all features, compared with 0.2916 for
XGBoost. The first Bayesian comparator is a hierarchical logit with player intercepts and player
slopes on distance. The second is a spatial item-response model with the SDCDM’s conversion field
and one continuous trait per player, a single-stage analogue of the three-stage model of Das and
Mondal (2026). Figure E.3(a) and Table 3 score the 8,658 of these shots that enter the SDCDM.


                                                            65
        a
                                                     Best logistic model                                Hierarchical logit
                Premier League 2021/22 · Wyscout
               Men's leagues 2015/16 · StatsBomb
              Premier League 2015/16 · StatsBomb
            Women's leagues 2023/24 · StatsBomb
                       Bundesliga 2023/24 · Impect

                                                     Spatial item-response model                        Provider's own xG
                Premier League 2021/22 · Wyscout
               Men's leagues 2015/16 · StatsBomb
              Premier League 2015/16 · StatsBomb
            Women's leagues 2023/24 · StatsBomb
                       Bundesliga 2023/24 · Impect                                                                no provider xG

                                                     −2   0      2      4      6     8     10    12     −2    0      2     4       6    8     10     12
                                                              SDCDM's log loss minus the comparator's, per 1,000 shots


         b
                                                     Leave one                           Forward                         Fixed
                                                     matchday out                        chaining                        hold-out
             Premier League 2021/22 · Wyscout
               SDCDM, summed                                                 21/38                            4/7                             10/10
               SDCDM, largest per possession                                 20/38                            4/7                              8/10
               Logistic xG, largest per possession                           21/38                            0/7                              0/10
               Provider's own xG, summed                                     13/38                            1/7                              0/10
             Three leagues 2015/16 · StatsBomb
              SDCDM, summed                                                 59/114                            4/7                             10/10
              SDCDM, largest per possession                                 67/114                            6/7                             10/10
              Logistic xG, largest per possession                           66/114                            5/7                             10/10
              Provider's own xG, summed                                     60/114                            4/7                              8/10

                                                          0          0.05     0.10           0        0.05   0.10              0       0.05        0.10
                                                       MSE of goals per team-match minus that of the summed logistic xG


Figure E.3: Held-out predictive comparisons. (a) The SDCDM’s log loss per 1,000 shots minus that of each
comparator on the shots scored by every model under match-grouped five-fold cross-validation, with 95%
intervals from resampling matches. Values below zero favor the SDCDM. (b) Mean squared error of goals per
team-match minus that of summed logistic expected goals, with 95% intervals from resampling matchdays
(leave one matchday out) or the range over folds (forward chaining and fixed hold-out). The numbers count
the folds in which a method beats summed expected goals, and “largest per possession” counts only the best
chance of each possession.


On these shots, the SDCDM’s log loss is 0.2911, between 0.2907 for the spatial item-response
model and 0.2916 for the best logistic regression, with the hierarchical logit at 0.2919. Under
match-grouped five-fold cross-validation, the SDCDM matches the best logistic regression on four of
the five data sets, including the 2021/22 Premier League at −0.0006 [−0.0016, +0.0006]. It trails
the best logistic regression only on the 2015/16 Premier League fitted on its own, by 0.9%, or
+0.0022 [+0.0001, +0.0044]. Relying on additional features and training data unavailable to us,
the providers’ own models achieve the lowest log loss on three data sets. On the 2021/22 Premier
League, however, they tie the SDCDM, with a difference of +0.0034 [−0.0003, +0.0070].
   We next aggregate shot predictions to team-match goals by evaluating each shot’s goal probability

                                                                            66
under the shooter’s finishing posterior (Figure E.3(b)). Across three 2015/16 leagues (Premier
League, La Liga, and Serie A), summing the SDCDM’s player-adjusted expected goals over the shots
yields lower mean squared error than summed logistic expected goals under every validation scheme.
Under leave-one-matchday-out validation, the SDCDM lowers the error from 1.3010 to 1.2938 and
beats the logistic baseline on 59 of the 114 matchdays, although the matchday-resampled interval
[−0.0194, +0.0047] covers zero. On a fixed hold-out split, the error drops from 1.4380 to 1.4216,
and the SDCDM outperforms the baseline in all ten splits. In the single 2021/22 Premier League
season, the fixed hold-out again favors the SDCDM in all ten splits, by −0.0149 on average, whereas
leave-one-matchday-out differences stay within sampling variation. Counting only the largest chance
per possession under leave-one-matchday-out validation helps both methods similarly, lowering
the 2015/16 error from 1.2938 to 1.2915 for the SDCDM and from 1.3010 to 1.2980 for logistic
expected goals. Across the 8,237 possessions of 2021/22, the same rule lowers the error from 1.3628
to 1.3589 for the SDCDM and from 1.3660 to 1.3621 for logistic expected goals. Within-season
forward chaining cannot separate the two methods because its first two folds train on only 10 and 14
matchdays. Under every scheme, Wyscout’s own expected goals predict team goals less accurately
than the summed expected goals of either the SDCDM or the logistic model.
    To test the count layer on the 2021/22 Premier League, we fit each count model on four of the
five folds and predict every player’s held-out shot counts by cell and mode given minutes played. We
score the 2,160 player-folds by log predictive density and by the ranked probability score of counts
across 100 random cell rectangles. Removing the style attributes lowers held-out log predictive
density by 789 ± 83, and the model with attributes achieves lower ranked probability scores in
every fold. In contrast, the three comparison models with a count layer (the shared-attribute,
saturated, and continuous joint models) stay within one and a half standard errors of the SDCDM
(Figure E.2(b)).
    These benchmarks also clarify where standard summaries perform adequately. At the shot level,
logistic expected goals match the SDCDM, and over a single season their aggregated team-level
predictions differ only within sampling variation when matchdays are left out in turn. Raw goals
above expectation also place the same three over-performers, Son, De Bruyne, and Vardy, at the
head of the finishing rankings. However, raw totals do not separate temporary scoring runs from
repeatable finishing skill. The SDCDM shrinks most of that excess toward zero, in line with the
weak persistence of finishing (Section F.1) and the forward forecasts (Section F.2).

E.4    Comparison models
Four alternative models share the SDCDM’s data, likelihood layers, and covariates, with each alter-
native changing one component of the specification. The conversion-only model, which corresponds
to the setting of Proposition 2, estimates finishing lifts of similar size to the SDCDM’s but leaves
the finishing prevalences at their prior (Section 4.2). In the shared-attribute model, where each
style attribute also governs conversion in its zone, the 2015/16 central finishing lift falls from 0.22
to 0.07 [0.00, 0.20]. Because shot counts hold far more information per player than goal outcomes
do, the shared attribute acts mainly as a shot-location indicator and obscures conversion differences.
The SDCDM therefore keeps the style and finishing blocks distinct. A saturated model places
an unrestricted distribution over all 256 profiles and yields similar lifts, but the intervals of all
its style–finishing associations cover zero, and its finishing prevalences remain near the center of
the uniform prior. Finally, a continuous joint model replaces the binary attributes with Gaussian
style and finishing effects coupled within each zone on the log-odds scale. Its finishing standard

                                                  67
deviations are small, and all its couplings have 95% intervals covering zero; the largest 2015/16
coupling, between long-range shooting and long-range finishing, is positive, in line with the link
through perimeter threat in the deep layer.
    The central, wide-angle, and long-range finishing estimates of the four models follow, for the
2015/16 men’s leagues, the 2023/24 women’s leagues, and Impect’s 2023/24 German Bundesliga in
turn.
• Conversion-only: lifts of 0.22, 0.23, and 0.35; 0.34, 0.23, and 0.58; and 0.33, 0.34, and 0.35.
   Prevalence log-odds retain posterior standard deviations of 0.95 to 1.04 under an N (0, 1) prior.
• Shared attributes: lifts of 0.07, 0.18, and 0.42; 0.13, 0.07, and 0.15; and 0.21, 0.28, and 0.18.
• Saturated: lifts of 0.24, 0.20, and 0.38; 0.40, 0.20, and 0.59; and 0.36, 0.34, and 0.36. All 15
   style–finishing log odds ratios have 95% intervals covering zero across all three data sets, and
   finishing prevalences stay at 0.50 to 0.51, the center of the uniform prior.
• Continuous joint: finishing standard deviations of 0.07, 0.19, and 0.21; 0.11, 0.19, and 0.28;
   and 0.16, 0.28, and 0.24. All couplings have 95% intervals covering zero, including the 2015/16
   long-range coupling, 0.58 [−0.10, 0.98].
    The residualized goals above expectation of Bajons and Kook (2026) use no latent classes and
barely reorder raw values, with rank correlations of 0.994 to 0.998. Among 578 players in the
2015/16 men’s leagues, only 12 attain one-sided p < 0.05, compared with 29 expected by chance. In
the 2021/22 Premier League, 9 of 155 players reach one-sided p < 0.05, compared with 7.8 expected
by chance. After applying the correction of Benjamini and Hochberg (1995), no player’s excess
remains significant in any data set. In 2021/22, Son (22 goals from 11.3 cross-fitted expected goals),
De Bruyne (15 from 5.4), and Vardy (15 from 7.9) lead this ranking, the same three players who
head the SDCDM’s finishing ranking.

E.5    Decompositions and shot swaps
We compute a player’s expected goals per 90 minutes from their expected shot counts by zone and
mode, converting each at its cell’s average chance quality under the player’s finishing posterior. Each
player is compared with two reference players who share the same position, game-state exposure, and
minutes, and who hold the population’s attribute probabilities and a frailty of one. One reference
plays for a team of league-average strength and the other plays for the player’s own team, and their
difference defines the player’s team context. We then split the difference between the player and the
same-team reference using symmetric Kitagawa–Oaxaca weights (Kitagawa, 1955; Oaxaca, 1973)
into creation, from the player’s shot choices, and finishing, from the player’s conversion. Together,
the three components sum to the player’s gap relative to the league-average reference (Figure E.4).
    A pairwise contrast splits the gap between two players’ expected goals per 90 minutes into
team context (expected shots added by each team), creation (expected shots in a league-average
team), and finishing (goal probabilities). The first two terms value shots at the players’ average
goal probabilities, and the third values goal probabilities at their average expected shots, so the
three sum to the gap. Because league-average expected shots retain each player’s positional baseline,
the creation component for two players in different positions includes the difference between those
position baselines.
    Kane and Son illustrate how this pairwise split separates shooting opportunity from conversion
(Table E.1). Although Son outscored Kane over the 2021/22 season by 22 goals to 13, Kane ranks
ahead in expected goals per 90 minutes. Kane averages 0.336 (8th in the league) compared with
0.307 for Son (15th), a gap of +0.029 [−0.045, +0.068]. As teammates, they have nearly identical

                                                  68
  a
                                       Expected goals            Team context            Creation               Finishing
       Ronaldo                                         0.426                 272                        1                   127
       Man. United, FWD
       Salah                                           0.418                    11                      2                   11
       Liverpool, WIDE
       Kane                                       0.336                         50                  23                      319
       Tottenham, FWD
       Vardy                                     0.314                       315                    11                         3
       Leicester, FWD
       Son                                       0.307                          57                      5                      1
       Tottenham, WIDE
       De Bruyne                               0.231                            18                      7                      2
       Man. City, MID

                                 0.0     0.2     0.4           −0.1 0.0 0.1 0.2      −0.1 0.0 0.1 0.2       −0.1 0.0 0.1 0.2



  b
                                               Gap               Team context            Creation               Finishing
        Kane minus Son
        Tottenham teammates
        Salah minus Son
        Liverpool, Tottenham
        Ronaldo minus Kane
        Man. United, Tottenham
        Salah minus De Bruyne
        Liverpool, Man. City

                                   −0.1 0.0 0.1 0.2            −0.1 0.0 0.1 0.2      −0.1 0.0 0.1 0.2       −0.1 0.0 0.1 0.2
                                                                            Expected goals per 90 minutes


Figure E.4: Team context, creation, and finishing behind expected goals per 90 minutes in 2021/22 (posterior
means with 95% intervals). (a) Each player’s expected goals (marked in club colors) against a reference
player with the same position, game states, minutes, and population attribute probabilities in a team of
league-average strength (diamond), alongside the three terms that make up the gap and their ranks among
the 326 regular players. (b) The corresponding pairwise split between two players, where creation is compared
in a league-average team and therefore includes any difference between their position baselines. Kane’s edge
over his teammate Son comes from creation, partly offset by Son’s finishing.


team context, differing by +0.004 [−0.008, +0.014]. Kane’s advantage comes instead from chance
creation, where he leads Son by +0.051 [+0.026, +0.079], a margin that includes the difference
between forward and wide-player baselines. When each player is measured against a reference player
in his own position, however, Son’s creation (+0.085) exceeds Kane’s (+0.046, Figure E.4(a)). Son’s
stronger finishing offsets part of Kane’s edge, contributing −0.026 [−0.096, +0.001] when comparing
Kane with Son.
    Other contrasts in Table E.1 separate team context from individual creation in opposite directions.
Liverpool’s Salah leads Son by +0.111 [+0.043, +0.147] expected goals per 90 minutes. Almost all
of that difference reflects Liverpool’s team context, which adds +0.106 [+0.025, +0.191]. Ronaldo
at Manchester United illustrates the opposite case. His 0.426 expected goals per 90 minutes rank
second in the league even though his team context is effectively zero at −0.016 [−0.060, +0.037]
(272nd). His output comes instead from chance creation, where his +0.168 [+0.112, +0.214] is the


                                                                   69
Table E.1: Pairwise contrasts in expected goals per 90 minutes in the 2021/22 Premier League, reported as
second player minus first with 95% intervals below. Creation includes the gap between the players’ position
baselines.

                 Son → Kane         Son → Salah       Kane → Ronaldo     De Bruyne → Salah
Gap                 +0.029             +0.111              +0.089              +0.187
                [−0.045, +0.068]   [+0.043, +0.147]   [+0.064, +0.116]     [+0.146, +0.227]
Team context        +0.004             +0.106              −0.057              +0.047
                [−0.008, +0.014]   [+0.025, +0.191]   [−0.170, +0.048]     [−0.021, +0.113]
Creation            +0.051             +0.021              +0.139              +0.152
                [+0.026, +0.079]   [−0.053, +0.091]   [+0.040, +0.238]     [+0.096, +0.215]
Finishing           −0.026             −0.017              +0.008              −0.011
                [−0.096, +0.001]   [−0.077, +0.003]   [−0.003, +0.027]     [−0.045, −0.001]



highest in the league. Similarly, Vardy offsets Leicester’s negative team context (−0.041, 315th)
through strong chance creation (11th), whereas De Bruyne combines Manchester City’s team context
(18th) with high creation for a midfielder (7th).
    Setting every team effect to zero lowers expected goals per 90 minutes by 0.08 to 0.14 for leading
attackers at dominant teams, reducing Salah’s from 0.418 to 0.291. For attackers at weaker teams,
the same adjustment raises expected output, lifting Vardy’s from 0.314 to 0.373. However, team
context and creation are difficult to separate for the focal striker of a team that shoots often, such
as Kane at Tottenham in 2015/16, whose own shots help estimate the team effect.
    Both the conditional shot swaps in Table 4 and the additional comparisons below hold each
shot’s location, mode, covariates, opponent, and goalkeeper fixed. For every pair, all shots lie inside
the overlap set at an intensity ratio of 0.1. In 2021/22, applying Kane’s finishing to Ronaldo’s shots
changes Ronaldo’s model goals by −0.17 [−0.68, +0.17]. Similarly, applying De Bruyne’s finishing
to Salah’s shots changes Salah’s model goals by +0.58 [+0.04, +2.27]. In 2015/16, Messi’s finishing
on Suárez’s 132 shots yields 26.80 model goals compared with 27.29 under Suárez’s own finishing,
although Suárez scored 37. Across Messi, Ronaldo, Suárez, and Vardy, the largest swap alters a
season total by −0.53 [−2.37, +0.17] goals.

E.6    What attributes and game state are worth
Figure E.5(a) summarizes each attribute’s contrast, defined as the change in expected goals per 90
minutes when that attribute is switched on while the player’s position, team, minutes, and other
attributes remain fixed. This quantity describes an implied comparison under the fitted model
rather than the effect of an intervention. Across the 326 regular players, style attributes outweigh
finishing attributes, with aerial threat adding +0.074 [+0.057, +0.095] expected goals per 90 minutes
on average. Central-box shooting follows closely at +0.062 [+0.053, +0.071] expected goals per
90 minutes. The remaining style attributes average +0.024 for two-footed shooting, +0.017 for
long-range shooting, and +0.015 for wide-box shooting, whereas no finishing attribute averages
more than +0.013. Because each lift multiplies the baseline shot rate of a player’s position in that
zone, the contrasts scale with that baseline. Aerial threat, for example, adds the most for forwards,
reaching +0.358 [+0.266, +0.472] for Jota. Only 6 of the 71 players who hold aerial threat are
forwards, however, so such large values extrapolate beyond the group of players who typically hold
the attribute.


                                                      70
 a
                               Style attributes                                                             Mean over players [95%]
       Central-box shooting                                                         Welbeck                 +0.062 [+0.053, +0.071]
                                                                                    Brighton
         Wide-box shooting                    Salah                                                         +0.015 [+0.012, +0.018]
                                              Liverpool
       Long-range shooting                    De Bruyne                                                     +0.017 [+0.013, +0.021]
                                              Man. City
               Aerial threat                                                                   Jota         +0.074 [+0.057, +0.095]
                                                                                               Liverpool
       Two-footed shooting                               Salah                                              +0.024 [+0.017, +0.034]
                                                         Liverpool
                               Finishing attributes
           Central finishing                      Jota                                                      +0.013 [+0.001, +0.032]
                                                  Liverpool
       Wide-angle finishing           Salah                                                                 +0.003 [+0.000, +0.010]
                                      Liverpool
       Long-range finishing             Ziyech                                                              +0.007 [+0.001, +0.013]
                                        Chelsea

                                0.0               0.1                0.2          0.3                 0.4
                                      Expected goals per 90 minutes, attribute on minus off

 b
                      Total                                                                                 +0.011 [−0.012, +0.034]

     Selection (shot counts)                                                                                +0.011 [−0.002, +0.027]

                Conversion                                                                                  −0.000 [−0.017, +0.017]

                          −0.02           −0.01              0.00          0.01   0.02           0.03
               Expected goals per 90 minutes, trailing by one after the 75th minute minus level before it


Figure E.5: What attributes and game state are worth in expected goals per 90 minutes in 2021/22. (a)
Each attribute switched on versus off for each of the 326 regular players (dots), showing the mean across
players, its 95% interval, and the player with the largest contrast in club colors. No finishing attribute
averages more than 0.013. (b) Trailing by one goal after the 75th minute compared with being level before it,
split into the shots taken (selection) and their conversion.


    Time spent trailing by one goal after the 75th minute, rather than level before it, is estimated
to raise a regular player’s expected goals by +0.011 [−0.012, +0.034] per 90 minutes, although the
interval includes zero (Figure E.5(b)). This estimated increase comes entirely through shot selection,
at +0.011 [−0.002, +0.027], whose interval also includes zero. In contrast, conversion contributes
−0.000 [−0.017, +0.017]. When a team falls behind late in a match, its players shoot more often,
but their chances are converted at the usual rate. Because regular players spend only 3.7% of their
minutes trailing by one goal late in matches, compared with 41.3% level before the 75th minute, the
overall effect across a season is small.

E.7       Sensitivity
We checked sensitivity to the priors, the cell size, the spatial basis, the positivity constraints on
the loadings, and the number of finishing levels. We then removed parts of the model one at a
time, and Figure E.6 compares every sensitivity path and ablation with the main fit. Every fit
achieves R
         ˆ︁ ≤ 1.003 and produces no divergences. We record a profile change whenever any attribute
crosses posterior probability one half, and the leave-one-player-out difference (Vehtari et al., 2017)


                                                                      71
 a Spatial basis: elpd difference from the main fit, by the functions of each count field
     0
                                                                                                                      main fit
 −200
 −400

         7×4                       10×6                       14×8               18×10         22×12        26×14      30×16     34×18

 b Sensitivity paths and ablations
    Central-box shooting    Wide-box shooting           Long-range shooting          Central finishing

    Wide-angle finishing    Long-range finishing        Main fit's lift
  Cells and priors
    1-yard cells                                      not defined
    3-yard cells                                      not defined
    Deep-intercept prior scale doubled
    β prior scale halved
    β prior scale doubled
    τ prior scale halved
    τ prior scale doubled
    Shorter length-scale prior
    Longer length-scale prior
    Lower frailty prior
    Higher frailty prior
    Cell-clustering prior
  Ablations and attribute counts
    Poisson counts (no frailty)
    No game-state terms
    No opponent or goalkeeper terms
    Zone intercepts instead of fields
    Lifts varying with distance
    One finishing attribute
    One meta-attribute
                                          −1,000        −10         0     10 0      20    40     60      80 0.1     0.3    0.5      0.7
                                                   Elpd difference               Profiles changed (%)             Finishing lifts


Figure E.6: Sensitivity of the 2021/22 Premier League fit. (a) Leave-one-player-out expected log predictive
density (elpd) of alternative spatial bases minus the main fit’s, ±1 standard error, by the count field’s
functions in depth and across (the conversion field has one more function each way in the smallest basis
and two in the others). (b) For each sensitivity path and ablation, the elpd difference, the share of the 326
regular players whose profile changes (bar) and the largest single-attribute change (dot), and the finishing
lifts against the main fit’s (dashed).


is undefined when the cells change.
     Halving or doubling the prior scales of the style and finishing lifts, or altering the length-scale
and frailty priors, changes the profiles of 7% to 15% of regular players. These shifts occur mostly
through wide-angle finishing, and the leave-one-player-out fit remains unchanged to within about
one standard error. The cell size matters more. Finer 1-yard cells change 21% of the profiles,
whereas coarser 3-yard cells change more than half, 54%, mostly through central-box shooting.
With 3-yard cells, no cell edge lies on the lateral boundaries of the goal area and the penalty area.
Cells along those boundaries therefore mix shots from two zones and blur the central zone that
central-box shooting describes.
     Leave-one-player-out predictive fit improves as the spatial basis grows from 7 by 4 up to 26 by
14 count-field functions and stays flat beyond that point (Figure E.6(a)). Relative to the main
fit, which uses 30 by 16 functions for the count fields and 32 by 18 for the conversion field, the
26 by 14 basis differs by −2.8 ± 3.3. Expanding further to 34 by 18 count-field functions changes


                                                                    72
expected log predictive density by +2.0 ± 2.7, so we selected the smaller of the two best-fitting
bases (Section C.1).
     In 2015/16, widening the deep-layer intercept prior to N (0, 22 ) moves the finishing lifts by at
most 0.09 and leaves forward-forecast accuracy for 2017/18 unchanged to within 0.001. In 2021/22,
this wider prior shifts the finishing lifts by at most 0.05 and changes 26% of the profiles, mostly
through wide-angle finishing (14%), as expected when one season determines finishing prevalences
only weakly (Section 4.2). Checking the sign of the style–finishing associations also matters because
a negative association reverses the SDCDM’s classification (Section D.3). In the saturated model,
which places no sign constraint on those associations, no interval excludes zero in 2015/16, the
women’s leagues, or the Bundesliga, so the positive loadings do not hide a negative association.
     A binary finishing attribute caps a player’s finishing credit at βz (1 − ϖ5+z ), where ϖ5+z is the
share of players holding that attribute. Extending each finishing attribute to three levels, with
lifts 0, βz , and βz + βztop and cumulative logits sharing the parent loading, does not change the
leave-one-player-out fit in any of the five data sets. The expected log predictive density differences
range from −0.6 ± 0.5 to +0.7 ± 0.8. However, the three-level extension spreads credit at the top of
the 2021/22 ranking, raising Son’s credit from 0.062 to 0.172 and De Bruyne’s from 0.073 to 0.149,
whereas Kane’s stays near zero.
     The ablations show which parts of the SDCDM matter for predictive fit. Removing the gamma
frailty worsens leave-one-player-out fit by 78 ± 23 and changes 51% of the profiles, and replacing the
two meta-attributes with one worsens fit by 37 ± 8 while changing 78% of the profiles. Replacing the
smooth fields with an intercept for each zone and mode, with the geometric terms kept, worsens the
fit by 2,468 ± 135 and changes 39% of the profiles, most often through central finishing. Replacing
them with a clustering prior on the cells worsens fit by 1,239 ± 80 and changes 72% of the profiles.
In contrast, dropping game-state or opponent and goalkeeper terms, letting each finishing lift vary
with distance within its zone, or using one finishing attribute instead of three leaves fit within
one standard error. Across these four variants, only 2% to 13% of the profiles change. We retain
the game-state terms because they provide the contrasts in Figure E.5(b), and the opponent and
goalkeeper terms because they adjust each shot’s scoring probability for the opposing team and
goalkeeper. Although one finishing attribute describes these data as well as three, we keep three so
that the shot swaps and contrasts can compare finishing zone by zone.


F     Other data sets and forecasts
This section collects the multi-season and multi-competition analyses of the Spatial Deep Cognitive
Diagnostic Model (SDCDM) on which Section 6 draws. We examine cross-season attribute persis-
tence, next-season forecasts, and fits to the other men’s leagues, women’s soccer, and the 2023/24
German Bundesliga recorded by Impect. Every fit shows the separation found in the 2021/22
English Premier League, with large, precise style lifts and small, uncertain finishing lifts.

F.1    Persistence across seasons
Figure F.1 gives the cross-season Pearson correlation, with a 95% bootstrap interval, for the men’s
pair of seasons in Figure 1 and three pairs of FA Women’s Super League (WSL) seasons. Each
comparison includes players with at least five shots and ten matches in both seasons. Among the
736 men in the 2015/16 StatsBomb data and the 2017/18 Wyscout data, expected goals per 90


                                                  73
 Season measures
     Goals above expectation
     Shots per 90 above expectation
     xG per 90

 Meta-attributes
     Box threat
     Perimeter threat

 Style attributes
     Central-box shooting
     Wide-box shooting
     Long-range shooting
     Aerial threat
     Two-footed shooting

 Finishing attributes
     Central finishing
     Wide-angle finishing
     Long-range finishing

                                       −0.5                          0                           0.5                       1
                                                     Correlation between two seasons of the same players
    Men's leagues, StatsBomb 2015/16 → Wyscout 2017/18 (736 players)               WSL 2018/19 → 2019/20 (64 players)
    WSL 2019/20 → 2020/21 (72 players)             WSL 2020/21 → 2023/24 (52 players)             95% bootstrap interval
              Each attribute in its own color, as in the other figures; season measures and meta-attributes in black


Figure F.1: Persistence from one season to the next in the men’s leagues and the FA Women’s Super League.
As in Figure 1, each row gives Pearson correlations, with 95% bootstrap intervals, between two seasons of the
same players with at least five shots and ten matches in both: the men’s leagues from StatsBomb 2015/16 to
Wyscout 2017/18 (filled circles; 736 players) and three pairs of WSL seasons (open markers): 2018/19 to
2019/20 (triangles; 64 players), 2019/20 to 2020/21 (squares; 72 players), and 2020/21 to 2023/24 (diamonds;
52 players), the last two seasons not consecutive. Colors identify the attributes as in the other figures. In
every pair, expected goals per 90 minutes (0.56 to 0.79) and shots above expectation (0.40 to 0.51) repeat far
more than goals above expectation (−0.13 to 0.23).


minutes correlate at 0.79 [0.76, 0.83]. Shots per 90 minutes above what position, team, and game
state predict also repeat, with a correlation of 0.43 [0.34, 0.51]. Goals above expectation, in contrast,
correlate at only 0.19 [0.08, 0.29]. We observe the same gap across the three WSL pairs, where
correlations range from 0.56 to 0.78 for expected goals per 90 minutes and from 0.40 to 0.51 for
shots above expectation. Over those same pairs, goals above expectation correlate at only −0.13 to
0.23.
    The posterior attribute probabilities show the same separation between shot choices and finishing.
In the men’s pair, box threat correlates across seasons at 0.76 and perimeter threat at 0.75, nearly
as high as expected goals per 90 minutes (0.79). For the five individual style attributes, correlations
range from 0.40 for two-footed shooting to 0.72 for aerial threat. Central finishing, however, has
a cross-season correlation of only 0.14, close to the 0.19 observed for goals above expectation.


                                                              74
Table F.1: Forecasting 2017/18 from 2015/16 per 90 minutes for the 699 regular players of both seasons,
evaluated by Pearson correlation, Spearman’s rank correlation, and root mean squared error (RMSE). Gain
is the forward log density per linked player above the population density, in nats. With club context, each
club’s 2015/16 team effect is kept for the same club in 2017/18. Carry-forward scales each player’s 2015/16
shots by zone and mode with the provider offsets. With club context, the SDCDM improves on carry-forward
for goals by every measure.

                              SDCDM      With club context    Carry-forward
Gain                            0.38            0.40                —
Shots            Pearson       0.855           0.874              0.880
                 RMSE          0.456           0.433              0.429
Goals            Pearson       0.717           0.764              0.739
                 Spearman      0.695           0.717              0.646
                 RMSE          0.108           0.100              0.110
Expected goals   Pearson       0.820           0.839              0.853
                 RMSE          0.082           0.077              0.074


Although wide-angle and long-range finishing reach 0.70 and 0.71, they do so mainly through their
link to perimeter threat in the deep layer. Across the WSL pairs, aerial threat correlates at 0.65
to 0.78 and box threat at 0.54 to 0.63, compared with −0.17 to 0.20 for central finishing. The
persistence gap between shot volume and conversion reported by McHale and Szczepański (2014)
therefore extends to where and how players shoot, even after adjusting for position and team.

F.2     Forecasting the next season
Turning from correlation to prediction, we use the 2015/16 fit to predict the 2017/18 season for all
1,329 linked players, with provider offsets estimated from the 2018 World Cup (Table F.1). Given
the 2015/16 fit and a player’s 2015/16 record, the forward predictive density of 2017/18 shots and
goals exceeds a population density from position and minutes alone by 0.38 nats per player. Under
this forecast, 67% of linked players achieve higher predictive density. Across deciles of predicted
scoring rate, forecast goals per 90 minutes track observed scoring closely, rising from 0.024 predicted
against 0.019 observed in the bottom decile to 0.360 against 0.384 in the top decile. Linked players
retain their 2015/16 position in this hold-out, whereas using each provider’s own position label
lowers the information gain from 0.38 to 0.20 nats per player.
    Retaining each club’s 2015/16 team effect for the same club in 2017/18 raises the gain to 0.40
nats per player. With that club context included, the SDCDM improves on carrying each player’s
2015/16 rates forward for goals by every measure in Table F.1 and for shot volume in every zone. On
goals, for example, its Pearson correlation is 0.764 against 0.739, and its Spearman rank correlation
is 0.717 against 0.646. Carry-forward remains marginally better on total shots, however, and the
SDCDM trails slightly on expected goals (0.839 against 0.853).
    In the WSL, a single provider records every season, and the forward predictive density gains
0.18 to 0.44 nats per player across the four hold-outs. The forecasts rank goals better than carried-
forward rates in all three consecutive season pairs, although carry-forward ranks goals better over
the three-year gap from 2020/21 to 2023/24 (Figure F.2). Without club context, however, the
forecasts under-predict the top predicted tenth in consecutive seasons, mainly players at Arsenal,
Chelsea, and Manchester City, who score 1.82 to 2.62 times their predicted totals. This shortfall


                                                    75
 a Information gain and accuracy of the forecasts                                                         b Top decile
                           Gain (nats)     Shots            Goals             Goals, rank    xG           Goals per 90
  Men's leagues
   15/16 → 17/18
  FA WSL
   18/19 → 19/20
   18/19 + 19/20 → 20/21
   19/20 → 20/21
   20/21 → 23/24
                            0.2      0.4   0.7        0.9    0.6        0.8      0.6   0.7   0.7    0.9     0.2   0.3   0.4   0.5

   SDCDM       SDCDM, club context         Carry-forward       Observed, top predicted decile (b)



Figure F.2: Forecasts for players with at least 900 minutes in both seasons, covering StatsBomb’s 2015/16
to Wyscout’s 2017/18 men’s leagues (699 players) and four FA Women’s Super League hold-outs (58, 87,
66, and 45 players). Panel (a) shows the forward log density per linked player above the population density
(gain, in nats) and the correlations per 90 minutes for shots, goals, and expected goals (Pearson, and for
goals also Spearman’s rank correlation). Panel (b) compares predicted goals per 90 minutes (markers) against
observed goals (ticks) in each model’s top predicted tenth. The SDCDM improves on the population density
in every pair and ranks goals better than carry-forward in consecutive seasons, whereas context-free forecasts
under-predict the WSL’s top tenth.


occurs because the context-free forecasts set every team effect to zero, whereas the WSL’s team
effects on shot counts spread about twice as widely as the men’s (0.28 to 0.36 against 0.16). Keeping
the known club, opponent, and goalkeeper effects together with each player’s shrunk chance quality
removes about two-thirds of the shortfall. The remainder lies in conversion, which is capped by a
binary finishing attribute held by 66% to 72% of players.

F.3    Men’s leagues over one and two seasons
Fitting the SDCDM to the four men’s leagues of 2015/16 reproduces the same separation between
shooting style and finishing found in the Premier League. Posterior expected goals stay within
7.0 of observed goals in every zone and mode, and the finishing lifts are 0.22, 0.25, and 0.45 for
central, wide-angle, and long-range finishing. In addition, the deep-layer intercepts of the finishing
attributes retain the spread of their prior. Across the leading attackers, the finishing terms stay
below 0.01 expected goals per 90 minutes. Although Suárez scored 37 goals from 23.7 expected
under StatsBomb’s model, his finishing term is only +0.009 [−0.000, +0.034], the third-largest
among 1,282 regular players.
    In the 2015/16 men’s leagues, the playing roles associated with the two meta-attributes stand
out clearly. Players with the highest posterior probabilities of box threat include aerial center-backs
(Dann, Godín, Huth, Koscielny, Thiago Silva, and Piqué) and target forwards (Giroud and Kießling).
Midfielders who arrive in the box (N’Doye, Fellaini, Kouyaté, and Iborra) also have high posterior
probabilities of box threat. Perimeter threat, on the other hand, is concentrated among forwards
who shoot from distance far more often than others in their position (Higuaín, Ibrahimović, Agüero,
Kane, Quagliarella, and Immobile). Wide attackers who regularly shoot from wide angles and
outside the box (Insigne, Mertens, Carrasco, and Keita) also hold high probabilities of perimeter
threat.
    Pooling the 2015/16 and 2017/18 seasons sharpens the finishing block by doubling the shots

                                                                   76
available per linked player. Among the 4,679 player-seasons, the 1,329 linked players each keep one
attribute profile and frailty across both seasons, while team, opponent, and goalkeeper effects stay
season-specific. Wyscout’s records take provider offsets by zone and mode (Figure A.1(b)). The
pooled finishing lifts rise to 0.55 [0.29, 0.84] for central finishing, 0.44 for wide-angle finishing, and 0.70
for long-range finishing. From one season to two, the log-odds finishing spread βz {ϖ5+z (1−ϖ5+z )}1/2
rises from 0.10 to 0.21 in the central zone, 0.13 to 0.22 for wide-angle, and 0.21 to 0.32 for long-range
finishing. Central finishing is held by 82% [52%, 96%] of player-seasons. In addition, long-range
finishing loads clearly on perimeter threat, at 3.24 [1.37, 5.67].

F.4    Women’s soccer
In the five women’s leagues of 2023/24, each league takes its own count and conversion offsets by
zone and mode, as the providers do in the pooled men’s seasons. This structure keeps differences
in league-wide shot volume and conversion out of the player attributes. The resulting fit shows
the same separation between shooting style and finishing, with style lifts ranging from 0.91 to 1.70
against finishing lifts of 0.16 to 0.49 whose credible intervals remain wide.
     One season of shots leaves finishing estimates heavily shrunk toward the population average.
Among the 23 players in the 2023/24 WSL with at least 30 footed shots, raw conversion above
expectation has a spread of 0.55 on the log-odds scale. In contrast, the players’ finishing estimates
have a spread of only 0.015 under the SDCDM and 0.039 under a continuous joint model. Chelsea’s
Lauren James, for example, scored 13 goals from 5.5 expected, a raw log-odds excess of +0.96. Her
posterior finishing estimate, however, is +0.04 under the SDCDM and +0.06 under the continuous
joint model. This strong shrinkage arises from binomial sampling variation, which dominates with
roughly 50 shots per player, rather than from the binary representation of finishing.
     Pooling four WSL seasons sharpens the central finishing lift to 0.73 [0.30, 1.12], while also
illustrating a limit of a binary attribute. Because 84% of players hold central finishing in that
fit, holding the attribute can raise a player’s estimate by at most about 0.11 log-odds above the
population average. Among the 42 players with at least 60 footed shots across those seasons,
posterior finishing credit has rank correlation 0.71 with their raw excess. Lucy Hope (+0.113),
Georgia Stanway (+0.101), and Arsenal’s Vivianne Miedema (+0.098) receive the largest credit,
sitting near that upper bound. Across the pooled seasons, Miedema scored 53 goals from 40.6
expected on 248 footed shots. A common binary attribute therefore separates weaker finishers from
the rest of the league, whereas it leaves little room to distinguish among the very best finishers.
Under the three-level extension of Section E.7, Miedema’s credit rises from +0.098 to +0.150.

F.5    A third provider and a later era
Fitting the SDCDM to Impect’s 2023/24 Bundesliga data yields the same separation of style and
finishing, with style lifts of 0.85 to 1.61 and finishing lifts of 0.30 to 0.32. Comparing those raw
records directly with Wyscout’s 2017/18 Bundesliga data might initially suggest that shots moved
closer to goal. Without adjustment, the share of shots from outside the box drops from 0.397 to
0.346, and the mean shot distance falls from 18.5 to 16.4 meters. However, each provider’s difference
from StatsBomb on shared matches (Section A.5) accounts for almost all of this shift. Net of both
provider gaps, the share of shots from outside the box changes by +0.002 ± 0.030. Under the same
adjustment, the mean shot distance changes by −0.25 ± 0.49 meters. Shot conversion likewise



                                                      77
changes by +0.004 ± 0.019 after accounting for both providers. Over these six seasons, we therefore
find no evidence of a shift in shot locations.




                                                78
