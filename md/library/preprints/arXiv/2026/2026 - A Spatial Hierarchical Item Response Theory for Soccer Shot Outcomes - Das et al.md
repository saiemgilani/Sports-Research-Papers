<!-- source: library/preprints/arXiv/2026/2026 - A Spatial Hierarchical Item Response Theory for Soccer Shot Outcomes - Das et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.00732 -->
<!-- authors: Sayan Das, Debashis Mondal -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-02; equations, tables and figures are NOT preserved - consult the PDF for those -->

# A Spatial Hierarchical Item Response Theory for Soccer Shot Outcomes

                                          A Spatial Hierarchical Item Response Theory for Soccer
                                                                                Shot Outcomes
                                                                      Sayan Das∗              Debashis Mondal†
arXiv:2612.00732v1 [stat.AP] 1 Dec 2026




                                                                        Department of Statistics and Data Science
                                                             Washington University in St. Louis, St. Louis, MO 63130, USA

                                                                                        Summary

                                                      We develop a stochastic framework for soccer shot outcomes that separates oppor-
                                                  tunity generation from the outcomes observed after a shot is taken. A realized shot
                                                  proceeds through three conditional stages: avoiding a defensive block, reaching the
                                                  target, and converting an on-target shot into a goal. The terminal goal probability is
                                                  therefore the product of three stage-specific probabilities. We model these stages using
                                                  hierarchical spatial item response models in which shots are stochastically generated
                                                  items and outcomes reflect structured group responses involving shooters, attacking
                                                  teams, defending teams, and defensive organization. Different latent abilities and
                                                  contextual variables may act at different stages, while separate spatial random fields
                                                  describe variation in block survival, targeting, and final conversion. Applied to eleven
                                                  seasons of English Premier League shot data, the framework provides stage-specific
                                                  estimates of player, team, formation, home, game-state, shot-condition, and spatial
                                                  effects, giving a detailed account of how these components combine to determine goal
                                                  success.

                                          Some key words. Biaxial field symmetry; continuation-ratio model; expected goals; intrinsic
                                          autoregression; item response theory; logistic regression; MCMC; spatial statistics; sports
                                          analytics
                                            ∗
                                                Email: d.sayan@wustl.edu. ORCID: 0009-0003-5558-9617.
                                            †
                                                Corresponding author. Email: mondal@wustl.edu. ORCID: 0000-0002-3444-4852.




                                                                                             1
1     Introduction
A goal is the end of a sequence of distinct events. A scoring opportunity must arise, and a
shot must be taken. The shot must then avoid a defensive block, reach the target, and finally
beat the goalkeeper. These stages need not depend on the same skills or contextual variables.
Team organization and defensive formation may be especially important for creating or
closing shooting lanes. Player execution may be more important for placing an unblocked
shot on target. Finishing and goal-prevention abilities become most relevant at the final
stage. Combining blocked, missed, and saved shots into a single “no-goal” outcome can
therefore hide important structure.
    This paper develops a statistical framework for separating these stages and applies it to
eleven seasons of English Premier League (EPL) shot data. Shots are not fixed in advance
or assigned according to an experimental design. Their times, locations, and contexts arise
from the evolving match. We therefore regard shot times as stopping times of an underlying
stochastic process. The law governing the generation of opportunities and shots is left un-
specified. Under the conditional structure developed in Section 2, inference on the outcomes
following a realized shot can proceed without modeling this opportunity-generation law.
    For the ith realized shot, let Bi = 1 indicate that the shot is blocked. Conditional on
Bi = 0, let Ti = 1 indicate that the shot reaches the target. Conditional on Bi = 0 and Ti = 1,
let Gi = 1 indicate that the shot results in a goal. Thus the four observed outcomes–blocked,
missed, saved, and goal–can be represented as

opportunity −→ shot −→ survives defensive block −→ reaches target −→ beats goalkeeper.

If Yi denotes the terminal goal indicator and Xi the recorded context of the shot, then the
chain rule gives

 Pr(Yi = 1 | Xi ) = Pr(Bi = 0 | Xi ) Pr(Ti = 1 | Bi = 0, Xi ) Pr(Gi = 1 | Ti = 1, Bi = 0, Xi ).

This identity requires no additional independence assumption. It separates three different
forms of success: getting the shot through the defensive screen, placing an unblocked shot on
target, and converting an on-target shot into a goal. This sequential decomposition is related
to continuation-ratio models for ordered categorical responses (Fienberg, 1980; Agresti, 2010).
In the present setting, however, each stage has its own player, team, contextual, and spatial
effects.
    This decomposition also gives different roles to persistent latent skills. We distinguish
opportunity-related components ζ (1) from execution- and conversion-related components ζ (2) .

                                               2
The first observable stage can depend on both. A clear shooting lane reflects opportunity
quality and team organization, while individual execution may also affect whether a player
can release a shot through defensive traﬀic. Once the shot survives the defensive screen, the
targeting and final-conversion stages depend only on execution- and conversion-related effects.
The components in ζ (1) do not parameterize the full process generating opportunities; they
represent persistent opportunity-related effects that remain reflected in the first observed
stage.
    The three stages therefore give the effects more specific meanings. Defensive formation
has its clearest role in the probability that a shot avoids a block. Player effects in the
targeting stage describe adjusted shot-placement or accuracy effects. Player effects in the
final stage describe adjusted finishing effects among shots that have already reached the
target. Defending-team effects can likewise have different meanings in the blocking and
final-conversion stages. The same broad predictor structure is used at all three stages, but
its coeﬀicients are stage-specific, allowing the importance and interpretation of each factor
to change along the pathway.
    We formulate these conditional models using spatial hierarchical item response theory.
In standard item response theory, an item is given to a respondent and the probability of
success depends on respondent ability and item diﬀiculty; see, for example, Bock and Gibbons
(2021). Related latent-ability models have also been used in sports (Miller, Bornn, Adams
and Goldsberry, 2014; Koopman and Lit, 2015; Albert, Glickman, Swartz and Koning, 2017;
Che and Glickman, 2024); see also Terner and Franks (2021); Kovalchik (2023). The present
setting differs in three ways. First, the items are generated by the match process: a shot and
its context are not fixed in advance. Second, the outcome reflects several agents, including
the shooter, attacking team, defending team, and defensive organization, rather than a single
respondent. Third, a realized shot produces a sequence of conditional binary responses,

                        Bi ,    Ti | Bi = 0,       Gi | (Bi = 0, Ti = 1),

and different latent skills can act at different stages. The resulting model may therefore be
viewed as a spatial, multistage item response model with stochastically generated items and
structured group responses. The main statistical contribution is a multistage IRT formula-
tion in which a realized shot passes through successive stages and different latent abilities
can act at different stages. This separates opportunity generation from post-shot inference
and allows player, team, formation, and spatial effects to be studied at the stage where they
arise.
    Spatial location also has a different meaning at each stage. Some locations provide clearer


                                               3
shooting lanes. Some make it easier to place an unblocked shot on target. Others make an
on-target shot easier or harder to convert. We therefore introduce three spatial random
fields,
                                     ψB ,    ψT ,     ψG.

The fields share the geometry of the soccer field but are otherwise distinct. Shots are first
oriented to a common attacking direction. Left–right reflection and shot foot then provide
a natural relation between mirrored locations. Each surface is modeled using a lattice-based
intrinsic Gaussian autoregression.
    Expected-goals models are widely used to estimate the probability that a shot results in
a goal (Lucey, Bialkowski, Monfort, Carr and Matthews, 2015; Understat, 2019; Robberechts
and Davis, 2020; Rahimian, Mihalyi and Toka, 2024; Scholtes and Karakuş, 2024). They
provide an important benchmark for terminal goal prediction. Our aim is different: we study
how this probability is built from block avoidance, targeting, and final conversion, and how
player, team, formation, contextual, and spatial effects enter these stages. Two shots can
have similar overall goal probabilities but very different stage-specific probabilities. The
intermediate outcomes allow these differences to be studied directly.
    The framework is applied to eleven EPL seasons and all participating teams. The size of
the dataset allows simultaneous estimation of player, attacking- and defending-team, forma-
tion, home, game-state, season, interaction, and spatial effects. The hierarchical structure
provides partial pooling across players, teams, formations, and other factors. The three-
stage decomposition gives these effects interpretations that cannot be obtained from a single
goal-versus-no-goal analysis.
    Figure 1 illustrates the spatial structure in the shot data, separated by shot foot and
match situation. The field geometry and the approximate reflectional patterns motivate the
spatial constraints used below.
    The rest of the paper is organized as follows. Section 2 develops the stochastic formu-
lation and sequential decomposition of shot outcomes. Section 3 develops the three spatial
hierarchical IRT models, including their stage-specific effects and posterior computation.
Section 4 presents the EPL analysis, and Section 5 gives the predictive comparisons. The
paper concludes with a discussion and extensions to richer freeze-frame and tracking data.


2     Stochastic models of opportunities and shot success
Let Ω denote the spatial domain of the soccer field, discretized into unit squares, and let
t = 1, 2, . . . denote discrete time steps, such as seconds or freeze frames. Let Ft denote the


                                              4
Figure 1: Shot locations by shot foot and match situation. Starting from the upper left
and moving clockwise: left-footed shots from open play, right-footed shots from open play,
right-footed shots from set pieces, and left-footed shots from set pieces. The shot locations
show strong spatial variation and approximate reflectional structure.

full state of the match at time t. In principle, Ft may contain player and ball locations,
possession, scoreline, tactical configuration, and other time-varying information.
   For each x ∈ Ω, let d(x, t) ∈ {0, 1} indicate whether a shot is taken from location x at
time t. We leave the stochastic law governing the evolution of the match and the generation
of shots unspecified. Write this law generically as

                                       q{Ft , d(·, t) | Ft−1 },

where {Ft } is the natural history of the match. Our interest is not in modeling when or
where shots are generated, but in the outcomes that follow once a shot has occurred.
   For convenience, suppose that the state process admits a Markov representation. Let

                                       τ1 < τ 2 < · · · < τ K

denote the successive shot times, where
                                       (                                )
                                                        X
                            τi = inf       t > τi−1 :         d(x, t) = 1 .
                                                        x∈Ω


These are stopping times with respect to {Ft }. Let xi denote the location of the ith shot.


                                                   5
We write
                                               Xi = H(Fτi , xi )

for the recorded context of that shot, where H selects the variables available for analysis.
Thus Fτi is the full match state, whereas Xi contains the information observed in the data.
The Markov construction is used only to formalize the stochastic generation of shots; the
statistical model below is stated in terms of the conditional distributions at the realized shot
times.
   We distinguish two collections of persistent latent effects,
                                                                             
                                                                  (2) (2) (2)
                             ζ = {ζ (1) , ζ (2) },       ζ (2) = ζB , ζT , ζG .

The components of ζ (1) describe opportunity-quality effects that remain visible after a shot
has been taken. Examples include persistent attacking-team ability to create a clear shooting
lane and defending-team ability to close such lanes or block attempts. These effects do not
parameterize the full opportunity-generation law q.
   The components of ζ (2) describe execution- and conversion-related effects at the three
                                      (2)
successive stages. Specifically, ζB contains execution-related effects associated with avoiding
                       (2)
a defensive block, ζT contains effects associated with placing an unblocked shot on target,
      (2)
and ζG contains effects associated with final conversion among on-target shots. These may
include stage-specific player, attacking-team, defending-team, and goalkeeper-related effects,
as appropriate.


2.1      Sequential outcomes following a realized shot
A realized shot has one of four observed outcomes: blocked, missed, saved, or goal. We
represent these outcomes through the sequence

   opportunity −→ shot −→ survives defensive block −→ reaches target −→ goal.

   For the ith shot, let                    
                                            1,      if the shot is blocked,
                                   Bi =
                                            0,      otherwise.

Conditional on Bi = 0, define
                
                1,   if the shot reaches the target, that is, is saved or results in a goal,
         Ti =
                0,   if the shot is missed.

                                                         6
Shots that hit the woodwork without scoring are included among the off-target shots. Con-
ditional on Bi = 0 and Ti = 1, define
                                  
                                  1,    if the shot results in a goal,
                           Gi =
                                  0,    if the shot is saved.

Thus,
                                    outcome Bi Ti Gi
                                        blocked          1      −          −
                                        missed           0          0      −
                                        saved            0          1      0
                                         goal            0          1      1
where a dash denotes that the response is structurally undefined because the shot did not
enter the corresponding risk set.
   The first stage lies between opportunity quality and shot execution. A shot taken through
a clear shooting lane is less likely to be blocked, but individual execution, such as a quick
release, can also affect this outcome. We therefore allow both groups of latent effects to enter
                                                                                                          
                                                                                                    (2)
                pB,i = Pr Bi = 0 | Xi , ζ   (1)
                                                  ,ζ   (2)
                                                             , δ B = pB Xi ; ζ             (1)
                                                                                                 , ζB , δB        .

Here δB denotes the observed contextual effects used in the blocking model.
   Conditional on surviving the block, we model the probability of reaching the target as
                                                                                                       
                                                                                                (2)
                 pT,i = Pr Ti = 1 | Bi = 0, Xi , ζ            (2)
                                                                    , δT       = pT       Xi ; ζT , δ T       .

This stage is primarily associated with shot placement and accuracy. The player effects in
this model therefore have a natural interpretation as adjusted shot-placement effects.
   Finally, among shots that reach the target, define
                                                                              
                                                                           (2)
             pG,i = Pr Gi = 1 | Ti = 1, Bi = 0, Xi , ζ (2) , δG = pG Xi ; ζG , δG .

This is the final conversion stage. The remaining outcome is goal versus save, so player
finishing and defending-team or goalkeeper-related effects have their clearest interpretation
here.




                                                        7
   The latent structure can therefore be summarized as

                                       stage                  persistent latent effects
                                                                                 (2)
                                      Bi = 0                          ζ (1) , ζB
                                                                           (2)
                                 Ti = 1 | Bi = 0                         ζT
                                                                          (2)
                            Gi = 1 | Bi = 0, Ti = 1                     ζG .

   Let Yi denote the terminal indicator that the ith shot results in a goal. By the chain
rule,

Pr(Yi = 1 | Xi ) = Pr(Bi = 0 | Xi ) ×Pr(Ti = 1 | Bi = 0, Xi )×Pr(Gi = 1 | Bi = 0, Ti = 1, Xi ).
                                                                                                                   (1)
This identity requires no additional independence assumption. It shows that terminal goal
success is composed of three distinct conditional successes: avoiding a block, reaching the
target, and converting an on-target shot.
   For the ith realized shot, the corresponding conditional likelihood contribution is
                                      Ti                  1−Bi   Gi                  (1−Bi )Ti
        Lshot
         i
                 1−Bi
              = pB,i  (1 − pB,i )Bi × pT,i (1 − pT,i )1−Ti      × pG,i (1 − pG,i )1−Gi           .


2.2       Separation from opportunity generation
The shot times τi , locations xi , and contexts Xi are generated by the evolving match. They
therefore do not form an externally specified or randomly sampled collection of items. The
main statistical assumption is that, after conditioning on the relevant shot context and
persistent effects, the post-shot outcomes do not depend further on the previous match
history.
   For the blocking stage, we assume
                                                                                                             
      Pr Bi = 0 | Fτi− , Xi , d(xi , τi ) = 1, ζ (1) , ζ (2) = Pr Bi = 0 | Xi , d(xi , τi ) = 1, ζ (1) , ζ (2) .

For the subsequent stages, we assume
                                                                                            
               Pr Ti = 1 | Fτi− , Xi , Bi = 0, ζ (1) , ζ (2) = Pr Ti = 1 | Xi , Bi = 0, ζ (2) ,

and
                                                                                                   
      Pr Gi = 1 | Fτi− , Xi , Bi = 0, Ti = 1, ζ (1) , ζ (2) = Pr Gi = 1 | Xi , Bi = 0, Ti = 1, ζ (2) .



                                                          8
The first relation allows block survival to depend on both opportunity-quality and execution
effects. The second and third state that, after a shot has passed the defensive screen, its
placement and final conversion do not depend directly on ζ (1) .
    Let
                                                   φ = (δB , δT , δG ).

The opportunity law q is left unspecified, while ζ (1) , ζ (2) , and φ index the conditional post-
shot models. Conditional on the realized shots and their recorded contexts, the likelihood
for these parameters is therefore

                                                                                  Y
                                                                                   K
                                          Lshot ζ      (1)
                                                             ,ζ   (2)
                                                                        ,φ =                 Lshot
                                                                                              i    .
                                                                                   i=1


Thus inference for the post-shot effects can proceed without specifying or estimating the
opportunity-generation law.
    Given a prior
                                                                          
                                                       π ζ (1) , ζ (2) , φ ,

the corresponding conditional posterior is

                                                                                                       Y
                                                                                                         K
                       π ζ   (1)
                                   ,ζ   (2)
                                              ,φ | D          ∝             π ζ   (1)
                                                                                        ,ζ   (2)
                                                                                                   ,φ         Lshot
                                                                                                               i    ,
                                                                                                        i=1


where
               D = {Xi , Bi ; Ti if Bi = 0; Gi if Bi = 0, Ti = 1 : i = 1, . . . , K} .

    The distinction between the full state Fτi and the recorded context Xi is important in
the application. The data contain shot location, formation, game state, and other recorded
variables, but they do not contain the complete positions of defenders, teammates, and the
goalkeeper at every shot. Nor do they directly measure instantaneous defensive pressure.
The conditional assumptions above should therefore be understood relative to the recorded
state used in the fitted model. Richer freeze-frame or tracking data can enlarge Xi and
weaken this approximation without changing the basic formulation.


3    Stage-specific spatial hierarchical IRT models
Section 2 shows that the terminal outcome of a realized shot is determined through three
successive stages. The shot must first avoid a defensive block, an unblocked shot must then


                                                                        9
reach the target, and an on-target shot must finally beat the goalkeeper. Let n denote the
total number of realized shots in the data. Accordingly, let

              IB = {1, . . . , n},         IT = {i : Bi = 0},             IG = {i : Bi = 0, Ti = 1}

denote the three risk sets. Define

                                 YiB = 1 − Bi ,          YiT = Ti ,         YiG = Gi .

Thus, success in Model B means that the shot is not blocked; success in Model T means
that an unblocked shot reaches the target; and success in Model G means that an unblocked,
on-target shot becomes a goal. For S ∈ {B, T, G}, following notations in Section 2.1 we
assume
                     YiS | pS,i ∼ Bernoulli(pS,i ),             logit(pS,i ) = ηiS ,       i ∈ IS .                   (2)

Each model is therefore fitted only to shots that have reached its stage. In particular, a
blocked shot is not recorded as a failure in Models T and G, and a missed shot is not
recorded as a failure in Model G; the later responses are structurally undefined for these
observations.
    The three models use the same hierarchical predictor structure but have distinct, stage-
specific parameters. This allows each covariate to operate differently at the three stages while
preserving a common interpretation and making their posterior effects directly comparable.


3.1      A common predictor for the three stages
For shot i, let ki and ji denote the attacking and defending teams, respectively; li the
defending formation; ai the player’s position and ci the player nested within that position; mi
the home–away indicator; qi the shot situation; bi the match-time interval; wi the attacking
team’s game-state advantage; si the season; hi the shooting foot; and xi the spatial cell from
which the shot is taken. For every S ∈ {B, T, G}, we specify

       S
ηiS = α1,k i
             − α2,j
                S
                    i
                      − κSli + ϕSai ,ci + βm
                                           S
                                             i
                                               + υqSi + τbSi + νwSi + ςsSi + ρShi ,xi + ϑSmi ,si + ϱS1,mi ,ki − ϱS2,mi ,ji ,
                                                                                                                      (3)

where
                                                  ϕSa,c = γaS + φSa,c .

Here, γaS is the effect of playing position and φSa,c is the deviation of player c from the
mean of position a at stage S. The parameters β S , υ S , τ S , ν S , and ς S represent the home,

                                                           10
shot-situation, time-interval, game-state, and season effects, respectively. The interaction
ϑS allows the home effect to vary by season, while ϱS1 and ϱS2 allow the home effect to vary
across the attacking and defending teams. The term ρSh,x is the stage-specific spatial effect
after accounting for the foot used to take the shot.
                                                                     S
   The signs in (3) follow the item-response interpretation. Larger α1,k and ϕSa,c increase
                                                       S
the probability of success at stage S, whereas larger α2,j and κSl represent greater resistance
from the defending team and formation and therefore enter the predictor negatively. The
substantive meaning of these effects changes across stages. In Model B, they concern whether
a shot passes through the defensive screen. In Model T , they concern whether an unblocked
shot reaches the target. In Model G, they concern final conversion among unblocked shots
that reach the target. The defending-team effect in Model G therefore represents team-level
final goal prevention, which may include goalkeeping, rather than isolated goalkeeper ability.
   By (1), conditional on the stage-specific parameters, the probability that a realized shot
becomes a goal is

                    Pr(Yi = 1 | Xi , stage-specific parameters) = pB,i pT,i pG,i .

Conditional independence of the observations is assumed within each stage after conditioning
on the latent effects and observed covariates. We assign separate priors to the parameters
of the three stages, so their posterior analyses may be conducted separately.


3.2    Item-response interpretation
Each realized shot can be viewed as an item presented successively to three response groups.
At the blocking stage, the attacking team and shooter act against the resistance of the
defending team and formation. Conditional on the shot avoiding a block, the second response
records whether the shooter places the ball on target. Conditional on reaching the target,
the final response records whether the attacking components overcome the defending team’s
final line of goal prevention. The relevant abilities and diﬀiculties are allowed to differ across
the three stages rather than being summarized by a single goal-versus-no-goal response.
   The stage-specific formulation is important because a covariate need not operate uni-
formly throughout the scoring mechanism. For example, a player may be especially effec-
tive at avoiding blocks without being unusually accurate after the shot is through, while
a defending team may suppress goals primarily through shot obstruction or through final
goal prevention. The models estimate these observable stage-specific associations; without
player-tracking or freeze-frame data, they are not interpreted as direct or causal measures
of defensive pressure.

                                                 11
3.3    Stage-specific spatial effects
Spatial location can affect the three stages of shot success in different ways. Some locations
provide clearer shooting lanes, some make it easier to place an unblocked shot on target, and
others make an on-target shot easier or harder to convert. We therefore estimate a separate
spatial field for each stage.
    Let Ω denote the regular lattice obtained by partitioning the attacking half of the field into
a dlen × dwdt grid. Let u and v denote the lateral and longitudinal coordinates, respectively.
Because teams switch ends during a match, we first orient all shot locations toward a common
goal. If xi = (ui , vi ) is the recorded location and χi ∈ {−1, 1} identifies the direction of attack,
the oriented location is (ui , vei ), where

                                              vei = χi vi .

After this transformation, the opponent’s goal lies in the same direction for every shot.
    For each stage S ∈ {B, T, G}, let

                                         ψ S = (ψxS : x ∈ Ω)⊤

denote the underlying latent spatial field, and let h = 0 and h = 1 indicate right- and
left-footed shots, respectively. We use the approximate left–right symmetry of the field by
reflecting the same latent surface according to the foot used to take the shot:

               ρSh,u,ev = ξhS + ψu,e
                                 S               S
                                   v 1{h = 0} + ψ−u,e
                                                    v 1{h = 1},      S ∈ {B, T, G}.               (4)

Thus, a left-footed shot at (u, ve) uses the same underlying spatial field as a right-footed shot
at the reflected location (−u, ve). The parameter ξhS allows an additional stage-specific effect
of the shooting foot. This construction permits footedness to interact with the side of the
field without requiring two unrelated spatial surfaces at each stage.
    The three fields ψ B , ψ T , and ψ G are otherwise distinct. The field ψ B describes residual
spatial variation in the probability that a shot avoids a block, ψ T describes residual spatial
variation in the probability that an unblocked shot reaches the target, and ψ G describes
residual spatial variation in the probability that an unblocked, on-target shot results in a
goal. These fields capture spatially structured associations remaining after adjustment for
the other modeled factors; they are not intended to replace instantaneous information about
defender or goalkeeper locations.
    For each stage, we assign an intrinsic Gaussian conditional autoregressive prior to ψ S ;


                                                  12
see, for example, Besag and Kooperberg (1995); Rue and Held (2005); Besag and Mondal
(2005); Lindgren, Rue and Lindström (2011); Dutta and Mondal (2015); Mondal and Chang
(2025). Let ωx,x′ denote non-negative symmetric neighborhood weights, with ωx,x′ > 0 only
when x′ is a neighbor of x, and define
                                                   X
                                           ωx+ =            ωx,x′ .
                                                   x′ ̸=x


The full conditional moments of the spatial effect at cell x are

                                 X ωx,x′ S                                            1
               E ψxS | ψ−x
                        S
                           , λSψ =           ψ x′ ,          Var ψxS | ψ−x
                                                                        S
                                                                           , λSψ =              .         (5)
                                    ′
                                   x ̸=x
                                         ωx+                                          λSψ ωx+

In the first-order specification used here, ωx,x′ = 1 when two cells share an edge and is zero
otherwise. Consequently, an interior cell has four equally weighted neighbors.
   Equivalently, the intrinsic precision matrix is λSψ R, where R is the graph Laplacian with
entries
                            Rx,x = ωx+ ,       Rx,x′ = −ωx,x′ ,           x ̸= x′ .

For a connected lattice, rank(R) = |Ω| − 1, and the intrinsic prior has the generalized density
                                      (                         )
                                           λSψ
          π(ψ S | λSψ ) ∝ (λSψ )rψ /2 exp − (ψ S )⊤ Rψ S              ,   rψ = rank(R) = |Ω| − 1.         (6)
                                            2

We use the same neighborhood matrix R at all three stages because the underlying field
geometry is unchanged, but allow distinct precision parameters, λB
                                                                 ψ,                         λTψ , and λG
                                                                                                       ψ , so
that the magnitude and smoothness of spatial variation may differ across block avoidance,
targeting, and final conversion.
   The intrinsic autoregressive construction smooths neighboring cells while retaining a
sparse precision matrix. Unlike a parametric distance–angle specification, it permits local-
ized and non-monotone spatial patterns. Higher-order neighborhood structures can be ac-
commodated in the same framework, although the analysis uses the first-order specification.
Moreover, as the lattice is refined, the first-order intrinsic autoregression has a continuum
connection with the de Wijs process; see Matheron (1971); McCullagh (2002); Besag and
Mondal (2005); Mondal (2015). This provides additional motivation for using the same
spatial construction on relative field coordinates across stadiums whose physical dimensions
may differ slightly.
   We do not impose a sum-to-zero constraint on ψ S . Because R1 = 0, adding a common
constant to all components of ψ S leaves the intrinsic prior penalty unchanged. We therefore

                                                   13
omit a separate intercept from (3). After centering the nonspatial factorial effects, the con-
stant component of ψ S represents the baseline log odds for stage S. This convention differs
from the more common specification with an explicit intercept and a centered spatial field.
Although the intrinsic autoregression prior is improper, the Bernoulli likelihood identifies
the constant component in the present data, which contain both successes and failures at
every stage. The resulting conditional posterior precision is therefore nonsingular.


3.4    Prior distributions and identifiability
All parameters are stage-specific, and the same prior construction is applied independently
for S = B, T, G. For a generic d-level nonspatial factor θ S = (θ1S , . . . , θdS )⊤ , we begin with
exchangeable Gaussian priors,
                                                      
                             θrS | λSθ ∼ N 0, (λSθ )−1 ,
                                       ind
                                                                   r = 1, . . . , d,

and impose
                                                X
                                                d
                                                      θrS = 0.
                                                r=1

This convention is applied to the attacking-team, defending-team, defending- formation,
position, home, situation, time, game-state, season, and shooting- foot effects. Thus every
coeﬀicient is interpreted as a deviation from the corresponding stage-specific average rather
than relative to an arbitrarily selected reference category. Separate constraints are imposed
on the attacking- and defending-team effects. For the nested player hierarchy, we use

                        X                 X
                                          na
                             γaS = 0,           φSa,c = 0       for every position a,
                         a                c=1


so that γaS represents the mean effect of position a and φSa,c represents a within-position
player deviation.
   For an interaction array, the sum-to-zero constraint is imposed over each margin. In
particular,
                    X                                      X
                        ϑSm,s = 0   for every s,                 ϑSm,s = 0    for every m,
                    m                                       s

with analogous constraints for the home-by-attacking-team and home-by-defending-team
interactions. These restrictions separate the interaction terms from their corresponding
main effects. No such centering restriction is imposed on the spatial field, for the reason
given in Subsection 3.3.


                                                      14
   Computationally, the last level of a constrained d-level factor may be written as the
negative sum of the first d − 1 levels. If θeS = (θS , . . . , θ S )⊤ denotes the free vector, its
                                                                           1             d−1
induced prior is
                                                                          
                             θeS | λSθ ∼ Nd−1 0, (λSθ )−1 (Id−1 + Jd−1 )−1 ,

where Jd−1 is the (d − 1) × (d − 1) matrix of ones. Hence the corresponding reduced prior
precision is λSθ (Id−1 + Jd−1 ).
    The precision parameters are assigned independent Gamma priors,

                             λSθ(ℓ) ∼ Gamma(aℓ , bℓ ),                         S ∈ {B, T, G},

where bℓ is the rate parameter. This construction also applies to the spatial precision λSψ .
The same hyperparameter values are used at all three stages.


3.5     Matrix representation
For stage S, collect the responses into Y S and the free coordinates of the nonspatial param-
eters, together with the full spatial vector, into θ S . Writing the parameters in LS blocks
gives
                                                                     X
                                                                     LS
                                                S       S   S               S S
                                            η =X θ =                       X(ℓ) θ(ℓ) ,                              (7)
                                                                     ℓ=1
       S
where X(ℓ) is the design matrix for block ℓ. For a constrained one-way factor, the reduced
prior precision is QS(ℓ) = I + J. For an interaction block, QS(ℓ) is the precision induced by its
marginal sum-to-zero constraints. For the spatial block, the full vector ψ S is retained and
QS(ψ) = R is singular.
    These blocks can be represented by the generalized prior
                                                                      (                                     )
                                                         rS /2               λSθ(ℓ)     S ⊤ S
                    π    S
                        θ(ℓ) | λSθ(ℓ)       ∝       λSθ(ℓ) ℓ exp           −            (θ(ℓ)         S
                                                                                              ) Q(ℓ) θ(ℓ)       ,   (8)
                                                                                 2

where rℓS = rank(QS(ℓ) ). For a proper nonspatial block, rℓS equals its number of free pa-
rameters, whereas rψ = |Ω| − 1 for the intrinsic spatial block. Although R is singular,
the likelihood contribution makes the spatial block’s conditional posterior precision positive
definite under the observed design.




                                                                15
3.6      Latent-variable representation and posterior simulation
Following the latent-variable data-augmentation strategy of Albert and Chib (1993) and
the normal scale-mixture representation of the logistic distribution developed by Held and
Holmes (2006), we construct a block Gibbs sampler for posterior inference. Fix a stage
S ∈ {B, T, G}. For every i ∈ IS , introduce a latent variable ZiS and an observation-specific
mixing precision λSi such that

                                                                            1 S −1/2
          YiS = 1{ZiS > 0},          ZiS | θ S , λSi ∼ N ηiS , (λSi )−1 ,     (λ )    ∼ KS,    (9)
                                                                             2 i

where KS denotes the Kolmogorov–Smirnov mixing distribution and

                                                   ηiS = (xSi )⊤ θ S .

Marginalizing over λSi produces a standard logistic error distribution and therefore recovers
the Bernoulli-logistic model in (2). The latent variables have different interpretations at the
three stages: ZiB , ZiT , and ZiG represent latent propensities to avoid a block, reach the target
conditional on avoiding a block, and score conditional on an unblocked shot reaching the
target, respectively.
   Conditional on θ S and λSi , the full conditional distribution of ZiS is normal and truncated
according to the observed response:
                                
                                                
                                N ηiS , (λSi )−1 truncated to (0, ∞),        YiS = 1,
                ZiS | · · · ∼                                                                (10)
                                
                                N η S , (λS )−1 truncated to (−∞, 0],
                                      i        i                              YiS = 0.

These variables can be sampled eﬀiciently using standard truncated-normal simulation rou-
tines.
   Let
                                      DλS = Diag{λSi : i ∈ IS },
         S
and let η−(ℓ) denote the linear predictor excluding the contribution of parameter block ℓ.
Conditional on the latent variables, the mixing precisions, and all other parameter blocks,
                                      S
the full conditional distribution of θ(ℓ) is
                                                                        
                                           S
                                          θ(ℓ) | · · · ∼ N µS(ℓ) , ΣS(ℓ) ,                    (11)




                                                          16
where
                                    S ⊤                              −1
                           ΣS(ℓ) = (X(ℓ)            S
                                           ) DλS X(ℓ) + λSθ(ℓ) QS(ℓ)     ,                 (12)
                                            S ⊤
                                                                    
                           µS(ℓ) = ΣS(ℓ) (X(ℓ) ) DλS Z S − η−(ℓ)
                                                               S
                                                                      .                    (13)

Although QS(ψ) = R is singular for the spatial block, the matrix in (12) is nonsingular for the
observed data because the likelihood contribution identifies the constant component of the
spatial field.
    The full conditional distribution of the precision associated with parameter block ℓ is
                                                                            
                                                    rℓS    1 S ⊤ S S
                   λSθ(ℓ) | · · · ∼ Gamma       aℓ + , bℓ + (θ(ℓ) ) Q(ℓ) θ(ℓ) ,            (14)
                                                     2     2

where bℓ is the rate parameter and

                                        rℓS = rank(QS(ℓ) ).

For a proper nonspatial block expressed in free coordinates, rℓS equals the dimension of that
block. For the spatial block,
                                   rψ = rank(R) = |Ω| − 1,

rather than |Ω|, because the ICAR precision matrix has a one-dimensional null space.
    Finally, the full conditional distribution of each observation-specific mixing precision
λSi does not belong to a standard distribution family. We sample these variables using
the rejection-sampling method of Held and Holmes (2006), with modifications for numerical
stability and memory eﬀiciency. These modifications are important because a separate latent
variable and mixing precision must be generated for every observation in each risk set, and
they improve numerical stability over the entire range of precision values encountered during
posterior simulation.
    The Gibbs sampler therefore cycles through the parameter-block precisions, the param-
eter blocks, the latent Gaussian responses, and the observation-specific mixing precisions.
Repeating these updates produces posterior draws for all unknown quantities. The same al-
gorithm is applied separately to Models B, T , and G using their respective risk sets. Because
the three parameter collections have independent priors and share no unknown parameters,
their posterior simulations can be performed separately.
    An alternative exact Gaussian augmentation for logistic regression is provided by the
Pólya–Gamma representation of Polson, Scott and Windle (2013). We retain the Kolmogorov–
Smirnov normal-mixture representation because it leads directly to the block Gaussian up-

                                                   17
dates used in our implementation.


4     Analysis of EPL soccer shots
For the analysis, we compiled EPL shot data spanning the 2014–2015 to 2024–2025 seasons
using the worldfootballR package (Zivkovic, 2025). The data include shot location, the
foot used, shot situation, match time and score state, home–away status, team formation,
and the attacking and defending teams. After excluding headers, own goals, rebounds, and
penalties, the final sample contains 82,598 realized shots, of which 26,521 were blocked and
27,210 of the unblocked shots reached the target; 7,594 shots resulted in goals. Thus, Model
B is fitted to all 82,598 shots, Model T to the 56,077 unblocked shots, and Model G to the
27,210 unblocked shots that reached the target. The overall conversion rate is 9.19%.
    All results below are conditional on a shot having been attempted. They therefore
describe success at successive stages of the post-shot mechanism, not a team’s ability to gen-
erate shooting opportunities. Unless stated otherwise, point estimates are posterior means
and intervals are 95% highest density intervals (HDIs). We first examine persistent team
and player effects, then the effects of match context, and finally the stage-specific spatial
surfaces.


4.1     Attacking and defensive team effects
To examine team performance jointly, we combine the attacking and defending effects of the
                                                                        S ⊤
teams at stage S ∈ {B, T, G} into the bivariate latent profile (α1,1
                                                                 S
                                                                     , α2,1               S
                                                                            ) , . . . , (α1,35    S
                                                                                               , α2,35 )⊤ .
                                                                            B
These profiles have stage-specific interpretations. At the blocking stage, α1,k measures the
                                                                       B
attacking team’s ability to produce shots that avoid a block, whereas α2,k measures the
defending team’s ability to prevent opponents’ shots from passing through the defensive
screen. The corresponding effects at the targeting and final-conversion stages describe the
ability to place unblocked shots on target and convert on-target shots, together with the
defending team’s ability to prevent these respective outcomes.
    We group teams separately at each stage using hierarchical clustering of their posterior
distributions. Let ϑSk and ΓSk denote the posterior sample mean and covariance matrix,
                                S ⊤
respectively, of αkS = (α1,k
                         S
                             , α2,k ) . The dissimilarity between teams k and k ′ is defined by
                                                                   h                                  
                    2                2                                     1/2 S         1/2 i1/2
              ∆Sk,k′ =     ϑSk − ϑSk′ 2 + tr       ΓSk + ΓSk′ − 2       ΓSk     Γk ′   ΓSk                 .   (15)

This expression is the squared 2-Wasserstein distance between the Gaussian distributions hav-


                                                      18
Figure 2: Posterior means of the attacking-team effect (horizontal axis) and defensive preven-
tion effect (vertical axis) for (i) avoiding a defensive block, (ii) reaching the target conditional
on avoiding a block, and (iii) scoring conditional on an unblocked shot reaching the target.
Larger values indicate greater attacking success or defensive prevention at the correspond-
ing stage. Dashed horizontal and vertical lines mark the league-average effects under the
sum-to-zero constraints. Plotting symbols show the stage-specific clusters obtained using
the posterior-distribution distance in equation (15).

ing the corresponding posterior means and covariance matrices. Although the marginal pos-
terior distributions of the team effects need not be exactly Gaussian, the resulting moment-
based dissimilarity incorporates both differences in estimated abilities and differences in
their posterior uncertainty. We apply Ward’s minimum-variance linkage separately at each
stage using hclust in R with method = "ward.D2"; see Murtagh and Legendre (2014). The
stage-specific dendrograms and selected cut heights are reported in Figure S1 in the Supple-
mentary Material, while Panels (i)–(iii) of Figure 2 display the posterior mean profiles and
the resulting clusters.
   Figure 2 shows immediately that team performance is stage-specific: teams that are
effective at producing shots that avoid a block are not necessarily those that place them on
target or convert them into goals. The most pronounced separation at the blocking stage
occurs along the defensive axis in Panel (i). Burnley is a clear outlier, with posterior mean
                  B                                                           B
defensive effect α2,6 = 0.23 (95% HDI: [0.15, 0.32]), followed by Hull City (α2,13 = 0.12)
                    B
and Wolverhampton (α2,35 = 0.09). By comparison, the attacking effects are more tightly
                                       B                         B
concentrated, with Nottingham Forest (α1,24 = 0.05), Hull City (α1,13 = 0.04), and West
                  B
Bromwich Albion (α1,33 = 0.03) among the teams whose shots are most likely to pass through
the defensive screen after adjustment for the shooter, location, formation, and match context.
These estimates should not be interpreted as overall defensive rankings, because a team may
also prevent opponents from generating shots, a mechanism outside the present conditional
model.

                                                19
   The ordering changes substantially once blocked shots are removed. In Panel (ii), Manch-
ester United has the largest attacking-team effect on reaching the target, with posterior
      T                                                            T
mean α1,20 = 0.09 (95% HDI: [0.00, 0.17]), followed by Tottenham (α1,31 = 0.06), Everton
  T                                   T
(α1,10 = 0.05), and Manchester City (α1,19 = 0.05). The defending-team effects at this stage
are considerably more concentrated around zero. Hence, after a shot has passed the defen-
sive screen, between-team differences appear to arise more strongly from the attacking side’s
ability to produce an accurate trajectory than from the identity of the defending team.
   A different contrast emerges at the final-conversion stage in Panel (iii). Manchester
                                        G
City has the largest attacking effect, α1,19 = 0.08 (95% HDI: [−0.02, 0.20]), with Chelsea
  G                             G                            G
(α1,8 = 0.06), Leicester City (α1,16 = 0.06), and West Ham (α1,34 = 0.05) also ranking
                                                                             G
highly. Manchester United has the largest defensive goal-prevention effect, α2,20 = 0.12
                                               G                        G
(95% HDI: [0.00, 0.25]), followed by Burnley (α2,6 = 0.09), Tottenham (α2,31 = 0.07), and
          G
Arsenal (α2,1 = 0.07). The joint plot therefore distinguishes several profiles: Manchester City
is predominantly attack-oriented at the final stage, Manchester United is defense-oriented,
and Tottenham combines relatively strong attacking conversion with strong final goal pre-
vention. Because Model G conditions on an unblocked shot having reached the target, its
defending-team effect is best interpreted as team-level final goal prevention, which may in-
clude goalkeeping, rather than as general defensive pressure or isolated goalkeeper ability.
Overall, the panels show that team performance is reorganized at successive stages of the
scoring process, a distinction obscured by a single goal or no-goal response.


4.2    Defensive-formation effects
Defensive formation is expected to act most directly at the blocking stage because it repre-
sents the broad organization of the defensive screen through which a shot must pass. Nev-
ertheless, Panel (i) of Figure 3 provides little evidence of systematic differences among the
formations in Model B. The posterior means of κB
                                               l are all close to zero, their posterior
distributions overlap substantially, and the corresponding 95% HDIs generally contain zero.
Thus, after accounting for the defending team, shooter, shot location, and match context, the
nominal formation label contributes relatively little additional information about whether a
shot is blocked.
   This finding does not imply that defensive organization is irrelevant to blocking. The
recorded formation is a coarse team-level description and does not reveal the positions of
individual defenders at the instant of the shot. Moreover, teams can implement the same
nominal formation using markedly different defensive lines, levels of compactness, and press-
ing strategies. Much of this variation may instead be absorbed by the defending team and


                                              20
spatial effects. The weak formation effects therefore suggest that nominal formation alone
is an inadequate proxy for the instantaneous defensive screen, rather than that defensive
positioning itself has no effect.
   The formation effects become somewhat more differentiated at the subsequent stages. In
Model T , the 4-1-4-1 formation has the smallest estimated defensive effect, approximately
−0.06, whereas the pooled “Other” category has the largest, approximately 0.05. The sep-
aration is more pronounced in Model G: the 4-1-4-1 has the largest estimated effect, ap-
proximately 0.11, while the 3-5-2 has the smallest, approximately −0.08. Under the sign
convention in which −κSl enters the linear predictor, a larger value represents stronger pre-
vention of success at the corresponding stage. Thus, the 4-1-4-1 is not especially effective
at preventing an unblocked shot from reaching the target, but it is associated with lower
conversion once the shot is on target.
   These later-stage contrasts should be interpreted cautiously. Formation is not a direct
measurement of the defensive configuration at the time of the shot, and Models T and G
are fitted to increasingly selected subsets of attempts. Consequently, the estimated effects
may reflect differences in the types of shots that survive the preceding stages, as well as per-
sistent team and goalkeeping characteristics associated with the formations. They represent
adjusted stage-specific associations rather than causal effects of changing formation.


4.3    Player and position effects
Player effects are modeled hierarchically within playing positions. For stage S ∈ {B, T, G},
the total effect of player c in position a is

                                         ϕSa,c = γaS + φSa,c ,

where γaS is the average effect of position a and φSa,c is the player’s deviation from that
positional average. The position and within-position player effects are separately centered,
as described in Subsection 3.4. Consequently, Panels (ii) of Figures 3, 4, and 5 compare
position effects, whereas Panels (iii) display the five players with the largest posterior mean
total effects ϕSa,c . These rankings therefore incorporate both the positional contribution and
the individual player’s deviation from that position.
   The position effects follow a coherent progression through the shot pathway. In Model B,
forwards have the largest positive effect on avoiding a block, with posterior mean γ5B = 0.06
(95% HDI: [0.03, 0.09]), followed by attacking midfielders (γ4B = 0.02). Defenders (γ1B =
−0.05) and defensive midfielders (γ2B = −0.03) have negative effects. A stronger separation
appears in Model T : attacking midfielders and forwards have posterior means γ4T = 0.17 and

                                                  21
Figure 3: Model B: (i) violin plot of the defensive team formation effect, (ii) violin plot of
the position effect, (iii) violin plot of the total effects of the top five EPL players (according
to posterior mean), (iv) histogram of the home effect, (v) histogram of the effect of open
play, (vi) violin plot of the time effect, (vii) violin plot of the game advantage effect, (viii)
violin plot of the seasonal effect, and (ix) histogram of the effect of shot from right foot. The
gray dashed vertical line in the histograms and the gray dot in the violin plot indicate the
posterior mean. The region between the gray dotted-dashed vertical lines in the histograms
and the error bars in the violin plots represents the 95% highest density credible interval.

γ5T = 0.16, respectively, whereas defenders have γ1T = −0.20. Thus, among realized shots,
players in advanced positions are more successful both at releasing attempts through the
defensive screen and at placing unblocked attempts on target.
   The ordering changes at the final-conversion stage. In Model G, attacking midfielders
have the largest position effect (γ4G = 0.09), followed by midfielders (γ3G = 0.06) and forwards
(γ5G = 0.02), while defenders have the smallest effect (γ1G = −0.14). Defenders as a group
are therefore less effective at converting shots that reach the target, which is consistent with
differences in shooting responsibilities and specialized finishing ability across playing roles.
   The individual rankings, based on posterior means of the total player effects ϕSa,c , provide a
more detailed and, in some cases, surprising picture. In Model B, the five largest total player
effects belong to Daniel Sturridge, Bryan Mbeumo, Pedro, Jamie Vardy, and Mohamed Salah,
all predominantly forwards. These effects describe success in producing an attempt that
avoids a block. Their concentration at the top may reflect separation from defenders, runs
behind the defensive line, rapid release of the shot, and selective shooting from opportunities
whose relevant features are not completely recorded. The available shot data do not allow
these mechanisms to be distinguished.


                                               22
   At the targeting stage, James Ward-Prowse has the largest estimated total player effect,
followed by Son Heung-min, Gylfi Sigurdsson, Chris Basham, and Marcus Rashford. This
ranking is consistent with interpreting ϕTa,c as adjusted shot-placement ability: after con-
trolling for location, situation, team, and other modeled factors, these players’ unblocked
attempts are especially likely to reach the target. The effect may combine superior placement
with selective shooting based on aspects of the opportunity unavailable in the data.
   The final-conversion ranking is the most unexpected. Four of the five largest total player
effects belong to defenders or fullbacks—Marcos Alonso, Aaron Cresswell, Ashley Young,
and Patrick van Aanholt—with Wilfried Zaha completing the group. This does not imply
that defenders are generally better finishers: the defender position effect remains negative.
Rather, these particular defenders have suﬀiciently large positive individual deviations to
offset their negative positional contribution and place their total effects among the largest
across all players. Their Model G observations nevertheless form a highly selected set. A
defender typically takes few shots, and still fewer both avoid a block and reach the target;
eligible attempts may consequently arise from particularly favorable set pieces, late runs, or
other situations not fully captured by the covariates. The wider posterior distributions for
several of these players also caution against overinterpreting their precise ordering.
   The contrast between position effects and individual rankings illustrates the role of the
hierarchical specification. Position effects describe average differences across playing roles,
while total player effects combine these positional contributions with individual deviations.
Consequently, exceptional players can rank highly even when their position has a negative
average effect. More generally, the changing rankings across Models B, T , and G indicate
that avoiding a block, reaching the target, and converting an on-target shot capture different
aspects of player performance.


4.4     Home effect
It is widely believed that a “home effect,” or home-field advantage, exists in soccer, with
teams generally performing better at home than away. According to Moskowitz and Wertheim
(2011), soccer exhibits one of the largest average home advantages among major sports, with
home winning rates ranging from approximately 60% in Asia and Africa to 69.1% in U.S.
Major League Soccer. At the match level, home-field advantage can be studied using models
such as the Bradley–Terry model and is often attributed, correctly or otherwise, to crowd
influence, familiarity with playing conditions, reduced travel fatigue, and psychological fac-
tors.
   Panel (iv) of Figures 3–5 shows that the posterior means of the home effect are negative


                                              23
Figure 4: Model T : (i) violin plot of the defensive team formation effect, (ii) violin plot of the
position effect, (iii) violin plot of the total effects of the top five EPL players, (iv) histogram
of the home effect, (v) histogram of the effect of open play, (vi) violin plot of the time effect,
(vii) violin plot of the game advantage effect, (viii) violin plot of the seasonal effect, and
(ix) histogram of the right-foot effect. The gray dashed vertical line in the histograms and
the gray dot in the violin plot indicate the posterior mean. The region between the gray
dotted-dashed vertical lines in the histograms and the error bars in the violin plots represents
the 95% highest density interval. For season effects, the x-axis label denotes the year, i.e.,
14 denotes the 2014-2015 season.

at all three stages. The effect is most clearly separated from zero in Model B, with posterior
mean β1B = −0.05 (95% HDI: [−0.08, −0.02]), indicating that a home-team shot is slightly
more likely to be blocked after adjustment for the other modeled factors. The corresponding
posterior means in Models T and G are β1T = −0.04 (95% HDI: [−0.07, 0.00]) and β1G = −0.03
(95% HDI: [−0.08, 0.03]), respectively, although these intervals provide weaker evidence of
systematic differences. Thus, home teams do not appear to possess a post-shot advantage
in avoiding a block, placing an unblocked shot on target, or converting an on-target shot.
    At first glance, these results appear to contrast with the familiar home advantage in
match outcomes. The empirical findings, however, help reconcile the two observations. The
overall conversion rates for shots taken by home and away teams are nearly identical, at
9.17% and 9.22%, respectively, whereas home teams generate approximately 1.20 times as
many shots; see the empirical summaries in the Supplementary Material. This distinction
is important because the present models condition on a shot having already occurred and
therefore describe post-shot execution rather than opportunity generation. Home teams may
adopt a more attacking approach and create more attempts, possibly including marginal


                                                24
opportunities that would not be taken under a more conservative strategy. Even if the
probability of success from an individual attempt is similar or slightly lower, the greater
shot volume can produce a larger expected number of goals. The results therefore suggest
that match-level home advantage is driven more by opportunity creation and attacking
volume than by superior execution after a shot has been taken, consistent with the findings
of Graham (2025).


4.5    Situation effect
The sequential models reveal a striking reversal in the role of shot situation. Panel (v)
of Figures 3–5 displays the centered open-play level effect at each stage. Because the two
situation effects satisfy the sum-zero constraint, the corresponding open-play versus set-piece
log-odds contrast is 2υ0S . In Model B, the posterior mean open-play effect is υ0B = 0.24 (95%
HDI: [0.20, 0.28]), indicating that shots from open play are more likely to avoid a defensive
block. The effect becomes even larger in Model T , with posterior mean υ0T = 0.45 (95% HDI:
[0.40, 0.50]), so an unblocked shot is also substantially more likely to reach the target when
it arises from open play.
   These findings are consistent with the contrasting defensive environments of the two
situations. Set pieces generally allow the defending team to organize before the shot, position
players between the ball and the goal, and construct a defensive wall when appropriate.
Consequently, many set-piece attempts are eliminated at the blocking stage, while others
fail to reach the target. Open play is more dynamic and may provide clearer shooting lanes
before the defense becomes fully organized.
   The direction of the effect reverses in Model G. Conditional on the shot having both
avoided a block and reached the target, the posterior mean open-play effect is υ0G = −0.10
(95% HDI: [−0.19, −0.01]). Thus, among the highly selected set of on-target shots, set-piece
attempts are more likely to result in goals than otherwise comparable open-play attempts.
This does not contradict the lower overall success of set pieces. Rather, most set-piece
attempts fail at one of the first two stages; those that pass through the defensive screen and
reach the target form a selected group of particularly well-executed shots, which may be
diﬀicult for the goalkeeper to save.
   The three estimates therefore describe a filtering mechanism:

                       avoids a block              : open play favored,
               reaches the target | unblocked      : open play strongly favored,
              scores | unblocked and on target : set piece favored.


                                              25
A single goal-versus-no-goal model would combine these opposing effects and obscure the
stage at which the advantage or disadvantage of set pieces arises. Penalties remain excluded
because they constitute a fundamentally different scoring mechanism and have a highly
constrained spatial location.


4.6    Match-time effects
Panel (vi) of Figures 3–5 shows that the association between match time and shot success
differs across stages. In Model B, shots taken during the first 30 minutes have positive
effects (τ1B = 0.04 and τ2B = 0.04), whereas those taken during 31–45 and 46–60 minutes
have negative effects (τ3B = −0.02 and τ4B = −0.04). Early attempts are therefore relatively
more likely to pass through the defensive screen, while attempts near the end of the first half
and immediately after halftime are more likely to be blocked. One possible explanation is
that defensive structures are less settled during the opening phase, before teams have fully
adjusted to their opponents’ attacking patterns. This interpretation is necessarily tentative,
because the model does not observe the instantaneous positions of defenders.
   For Model T , the most prominent contrast occurs within the first half. The probability
that an unblocked shot reaches the target is highest during 16–30 minutes (τ2T = 0.04) and
lowest during 31–45 minutes (τ3T = −0.03); the remaining intervals lie closer to the stage
average. Together with Model B, these estimates identify the middle of the first half as a
comparatively favorable period for producing shots that both escape a block and reach the
target, whereas the final 15 minutes before halftime are less favorable at both stages.
   Model G has a different temporal profile. Conditional on an unblocked shot reaching
the target, the effects are negative during 16–30 and 31–45 minutes and become positive
during the second half, particularly from 60 minutes onward. Thus, on-target shots later
in the match are somewhat more likely to result in goals. Possible mechanisms include
defensive fatigue, substitutions, more open tactical configurations, and increased attacking
urgency. Because game advantage is included separately, these estimates represent residual
temporal variation beyond the recorded score state, but they should not be given a causal
interpretation.
   Overall, there is no single monotone late-game advantage throughout the scoring mecha-
nism. Early in the match, the relative advantage appears at the block-avoidance stage; later
in the match, it appears primarily at final conversion. The changing profiles provide further
evidence that obstruction, placement, and conversion respond differently to match context.




                                              26
4.7    Game-advantage effect
A team’s scoreline at the time of a shot (denoted as ν1S , . . . , ν7S in Model S ∈ {B, T, G}) is
consistently associated with success across all three stages. Panel (vii) of Figures 3–5 shows
a broadly increasing pattern as teams move from trailing to leading. Shots taken by teams
that are behind have negative effects, whereas those taken by teams leading by one or two
goals have positive effects. The contrast is particularly pronounced in Model B: teams with
a two-goal lead produce shots that are substantially more likely to avoid a defensive block
than teams trailing by two goals. The same ordering, although somewhat weaker, appears
in Models T and G. Thus, shots taken while leading are also more likely to reach the target
and, conditional on reaching it, to result in goals.
   These differences should not necessarily be interpreted as a direct psychological benefit
of being ahead. Game advantage changes the manner in which both teams play. A trailing
team generally attacks more urgently and may attempt shots from situations that remain
unfavorable in ways not fully captured by the recorded covariates. At the same time, its
opponent may defend more compactly. Conversely, a leading team can be more selective and
may generate shots through counterattacks against an opponent committing additional play-
ers forward. Consequently, the game-advantage effects may reflect changes in shot selection,
defensive organization, and available space, as well as differences in execution.
   The effects are less stable for teams leading by more than two goals, especially in Models
T and G, where the estimates return closer to zero and have greater posterior uncertainty.
Such match states are relatively uncommon and may involve substantial changes in effort,
substitutions, and tactical intensity. The clearest general conclusion is therefore that post-
shot success improves as the game state moves from trailing to a lead of approximately two
goals, rather than that it increases indefinitely with the size of the lead.


4.8    Season effect
Panel (viii) of Figures 3–5 presents the stage-specific season effects after adjustment for
teams, players, spatial location, and match context. All of the estimates are relatively small
compared with the principal player, game-state, and spatial effects. This indicates that the
post-shot scoring mechanism remained broadly stable over the eleven EPL seasons considered.
Nevertheless, decomposing goal scoring into three stages reveals modest temporal changes
that would be concealed in an analysis of terminal goals alone.
   For Model B, the effects are slightly positive in several earlier seasons, particularly 2016–
2017 (ς3B = 0.03) and 2017–2018 (ς4B = 0.04), and become moderately negative in some of the
                                                                                B
later seasons. The 2024–2025 season has one of the smallest estimated effects (ς11 = −0.05).

                                               27
Figure 5: Model G: (i) Violin plot of the defensive team formation effect, (ii) violin plot
of the position effect, (iii) violin plot of the total effects of the top five EPL players, (iv)
histogram of the home effect, (v) histogram of the effect of open play, (vi) violin plot of the
time effect, (vii) violin plot of the game advantage effect, (viii) violin plot of the seasonal
effect, and (ix) histogram of the effect of shot from right foot. The gray dashed vertical line
in the histograms and the gray dot in the violin plot indicate the posterior mean. The region
between the gray dotted-dashed vertical lines in the histograms and the error bars in the
violin plots represents the 95% highest density credible interval.




                                              28
This pattern suggests a modest decline over time in the probability that a realized shot avoids
a block, potentially reflecting changes in defensive organization or shot-blocking behavior.
    The targeting model exhibits the opposite broad tendency. Model T has negative effects
in the earliest seasons and generally positive effects from approximately 2019–2020 onward.
Thus, conditional on escaping a block, shots in the more recent seasons appear somewhat
more likely to reach the target. These changes may reflect improvements in shot selection,
placement, or technical execution, although the season effects cannot isolate a particular
mechanism.
    By contrast, the Model G season effects remain tightly concentrated around zero, with
no sustained increasing or decreasing pattern. Once a shot has passed through the defensive
screen and reached the target, its probability of beating the goalkeeper appears remarkably
stable across seasons. Taken together, the results suggest that the earlier stages of the
shot pathway may have evolved modestly—with more resistance at the blocking stage but
better placement among unblocked attempts—while final conversion has changed little. The
opposing changes in Models B and T may also help explain the relative stability of aggregate
shot-conversion rates over time.


4.9     Shot-foot effect
Panel (ix) of Figures 3–5 displays the posterior distribution of the right-foot level effect
ξ0S at each stage. Recall from (4) that the left-footed surface is obtained by reflecting the
underlying field, while ξhS supplies a global foot-level shift. Thus, ξ0S does not by itself
describe the complete difference between left- and right-footed shots at a fixed location; that
difference also depends on the values of the reflected spatial field. Under the sum-to-zero
constraint ξ0S + ξ1S = 0, the global right-versus-left log-odds contrast, after accounting for
reflection, is 2ξ0S .
    The main shot-foot effect is weakest at the blocking stage. In Model B, ξ0B = 0.02 (95%
HDI: [−0.01, 0.05]), providing little evidence of a systematic right-foot shift in the probability
of avoiding a block. The effect is clearer in Model T , where ξ0T = 0.04 (95% HDI: [0.01, 0.08]).
Thus, after allowing for the reflected spatial surface, right-footed unblocked shots are more
likely to reach the target.
    The posterior mean is also positive and somewhat larger in Model G, ξ0G = 0.05, although
its wider 95% HDI, [−0.01, 0.11], includes zero. The estimate therefore suggests a possible
right-foot shift in final conversion, but the smaller Model G risk set leaves greater uncertainty.
These effects may partly reflect that right-footed attempts are more often taken with a
player’s preferred foot; because preferred-foot information is not observed, they should not


                                               29
be interpreted as evidence of an intrinsic superiority of the right foot.
   Overall, the estimated global shot-foot shift is more prominent in Models T and G than
in Model B, with the strongest posterior evidence occurring at the targeting stage. The
visibly similar left- and right-footed Model G maps do not contradict this result. Reflection
is imposed by construction at every stage; it produces little visible lateral change when
the estimated underlying field is itself approximately symmetric about the center line. The
global shift ξhG and the lateral shape of ψ G are separate features of the model.


4.10     Spatial effects
Spatial location is central to all three models, but its interpretation changes across the stages
of shot success. We partition Ω using dlen = 57 and dwdt = 74, resulting in cells approximately
one square yard in size. If higher resolution is desired, the analysis can be repeated with
larger values of dlen and dwdt . Here, we focus on results from fitting the spatial models in
equations (4)–(5), using first-order intrinsic autoregressions with

                  1                                                             1
   S
E(ψu,v | · · · ) = {(ψu−1,v
                      S       S
                            +ψu+1,v     S
                                    )+(ψu,v−1   S
                                              +ψu,v+1 )},        S
                                                            Var(ψu,v |···) =        , S ∈ {B, T, G}.
                  4                                                            4λSψ

Other models (e.g., second-order intrinsic autoregressions with eight neighbors) yield essen-
tially the same results.
   Figure 6 presents posterior mean levels of ρSh,u,v . The first and second columns correspond
to left- and right-footed shots, and the rows correspond to Models B, T , and G. Darker
regions indicate larger contributions to the log odds of stage-specific success. Posterior
means and variances of the underlying fields ψ B , ψ T , and ψ G are reported in Figure S2 in
the Supplementary Material.
   The spatial pattern for avoiding a block, shown in Panels (i)–(ii), differs noticeably from
the patterns at the subsequent stages. The light region through the central area near the
penalty arc and the front of the penalty area indicates a relatively low probability that a
shot passes through the defensive screen. These are areas in which defenders are commonly
positioned between the shooter and the goal. Shots from wider or more distant locations
have larger block-avoidance effects and are therefore less likely to be intercepted before their
trajectories can be observed. This does not imply that they have higher overall scoring
probability.
   Models T and G, displayed in Panels (iii)–(vi), have more similar large-scale spatial
structures. In both models, the spatial contribution is generally largest in the central region
near the goal and decreases as the shot moves away. At the targeting stage, the left- and


                                                 30
Figure 6: Posterior mean levels of the stage- and foot-specific spatial effects ρSh,u,v . Panels (i)–
(ii) correspond to Model B, the probability that a realized shot avoids a defensive block;
Panels (iii)–(iv) correspond to Model T , the probability that an unblocked shot reaches the
target; and Panels (v)–(vi) correspond to Model G, the probability that an unblocked, on-
target shot results in a goal. The first and second columns show left- and right-footed shots,
respectively. Darker shades indicate larger contributions to the log odds of success at the
corresponding stage. Because the ranges of the spatial effects differ across the three models,
each row uses its own grayscale scale.




                                                 31
right-footed surfaces display a pronounced reflected lateral pattern: left-footed shots have
larger effects on the right side of the field, whereas right-footed shots have larger effects on
the left. This is consistent with an inward shooting angle and indicates that the relationship
between location and placement of an unblocked shot depends on the foot used. In Model
G, the underlying field is more nearly symmetric about the center line; reflecting it therefore
yields visually similar left- and right-footed surfaces, apart from their estimated global foot-
level shift.
    The maps also show that the spatial effects do not vary monotonically with distance or
shooting angle. Moving away from the goal initially reduces the targeting and conversion
effects, but the decline weakens, and in some peripheral regions partially reverses, at very
long distances or acute angles. This feature requires cautious interpretation because Models
T and G are fitted to selected risk sets. A long-distance attempt entering Model G is
not a typical long-distance shot: it has already avoided a block and reached the target.
Apparent increases in peripheral regions may therefore reflect selection of unusually well-
struck attempts or unrecorded shot characteristics; they do not imply that increasing the
shooting distance causally improves the probability of scoring.
    Finally, the posterior variance maps in Figure S2 in the Supplementary Material show the
expected relationship between uncertainty and the spatial density of eligible shots. Posterior
uncertainty is lowest in and around the penalty area, where shots are most frequent, and
increases near the field boundaries and at greater distances. It is most pronounced in Model
G, which is estimated from the smallest risk set. Reporting posterior uncertainty is therefore
particularly important when interpreting fine-scale features of the final-conversion surface.


4.11     Home interaction effects
Figure 7 presents the posterior distributions of the home-by-season interactions ϑSm,s for
Models B, T , and G in Panels (i)–(iii), respectively. Because these interactions are centered
over seasons, they describe seasonal deviations from the average home effect. The effects are
generally modest, but their patterns differ across stages. The largest positive deviation in
Model B occurs in 2019–2020 (ϑB
                              1,6 = 0.03), whereas the largest negative deviations in Models
T and G occur in 2021–2022 (ϑT1,8 = −0.05) and 2020–2021 (ϑG
                                                           1,7 = −0.05), respectively.
Thus, there is no uniform temporal pattern in the post-shot home effect across the three
stages. Although the Model G decline coincides with the season most affected by attendance
restrictions, the absence of a corresponding change across all three stages cautions against
interpreting it as a general crowd effect.
    The home-by-attacking-team and home-by-defending-team interactions, ϱS1,1,k and ϱS2,1,j ,


                                              32
Figure 7: Posterior distributions of the stage-specific home-by-season interaction effects ϑS1,s .
Panels (i)–(iii) correspond to Models B, T , and G, respectively. Positive values indicate that
the home contribution to the log odds of success in a given season exceeds its average across
seasons, whereas negative values indicate a smaller contribution. The points and vertical
intervals represent posterior means and 95% HDIs, respectively, and the horizontal dashed
line marks zero. Here the x-axis label denotes the year, i.e., 14 denotes the 2014-2015 season.

are reported in Figure S3 of the supplementary material. They indicate some team-level
heterogeneity, particularly at the final-conversion stage, but do not alter the principal con-
clusions from the team main effects. Although many individual interaction estimates are
small, Section 5 shows that removing the interaction structure increases both log loss and
Brier score for all three prediction tasks. We therefore retain the interactions in the full
model.


5    Predictive comparison
The predictive comparison serves two purposes. First, it assesses whether the full hierarchical
specification improves prediction relative to simpler alternatives. The full model includes con-
textual variables together with home-by-season and home-by-team interactions. Although
the posterior analysis describes their stage-specific associations, held-out prediction provides
a complementary assessment of whether retaining this structure improves predictive perfor-
mance. Second, we compare the three-stage model with xG, a widely used benchmark for
predicting the terminal goal outcome.
    We compare the full model with two simpler specifications. The first removes all interac-
tion terms from Models B, T , and G. The second further removes the shot-foot effect from


                                               33
Table 1: Held-out predictive performance of the proposed models and separately calibrated
Understat xG scores. LLS denotes log loss and BS denotes Brier score; smaller values indicate
better predictive performance.
                                            All shots    Unblocked shots       On-target shots
                    Model
                                        LLS       BS      LLS        BS        LLS        BS
                    Full model         0.262 0.074       0.337      0.101      0.502    0.166
                    No interactions    0.268 0.075       0.346      0.104      0.521    0.172
                    Reduced model      0.268 0.075       0.346      0.104      0.522    0.172
                    Calibrated xG      0.248 0.069       0.328      0.097      0.506    0.166


Model B and the defensive-formation effects from Models T and G. This additional reduc-
tion provides a sensitivity analysis of retaining shot foot at the blocking stage and formation
beyond that stage. Together, these comparisons assess whether the specified simplifications
can reduce model complexity without sacrificing predictive performance.
   The data are randomly divided into training (75%) and test (25%) sets, and all proposed
models are fitted using only the training data. Let pbB,i , pbT,i , and pbG,i denote the estimated
probabilities that shot i avoids a block, reaches the target conditional on avoiding a block,
and results in a goal conditional on reaching the target, respectively. The corresponding goal
probabilities are

                 pball bB,i pbT,i pbG,i ,
                   i = p                         pbunblocked
                                                   i         = pbT,i pbG,i ,      pbtarget
                                                                                    i      = pbG,i .

These are evaluated on all test shots, unblocked test shots, and unblocked on-target test
shots, respectively. Thus, the three comparisons evaluate the complete shot process, the
process after block avoidance, and final conversion among shots that reach the target.
   We also compare these predictions with the xG scores provided by Understat. Because
the three risk sets have different goal rates, the Understat scores are recalibrated separately
for each prediction task. Let qi denote the original xG score and let R denote the relevant
risk set. Using the corresponding training subset, we fit

                          logit Pr(Yi = 1 | qi , i ∈ R) = aR + bR logit(qi ),

and evaluate the resulting probabilities on the corresponding test subset. Thus, the calibra-
tion parameters are estimated without using the test outcomes.
   Table 1 supports the full specification. Removing the interaction terms increases both
log loss and Brier score for all three prediction tasks. Further removing the shot-foot effect
from Model B and defensive formation from Models T and G produces no improvement.
Thus, although many individual effects are modest, the richer specification improves held-

                                                         34
out prediction as well as providing the stage-specific interpretations used in the analysis.
    The comparison with xG gives a different perspective. For all realized shots, calibrated
xG has lower log loss and Brier score. The difference becomes smaller after conditioning on
block avoidance: the log losses are 0.337 and 0.328, and the Brier scores are 0.101 and 0.097,
for the full model and calibrated xG, respectively. Among unblocked shots that reach the
target, the two methods have essentially the same predictive performance. The full model
has a slightly lower log loss, 0.502 compared with 0.506, while both methods have Brier
score 0.166. The full model is competitive with xG after block avoidance and, at the final-
conversion stage, has essentially the same predictive performance, with a slightly lower log
loss.
    The two approaches also provide different information. xG predicts the terminal outcome
of a realized shot, so blocked shots, misses, and saves are combined into the same no-goal
outcome. The proposed model instead separates block avoidance, targeting, and final con-
version and estimates player, team, formation, contextual, and spatial effects at each stage.
More generally, short-horizon prediction may be improved by conditioning on information
close to the shot outcome, such as shot placement, trajectory, or defensive configuration.
Such variables may themselves reflect player or team ability, so conditioning on them can
absorb part of the effects one seeks to understand.
    The Understat scores should be viewed as an external benchmark because their training
data and full set of predictors are not available. We therefore cannot rule out overlap with
our test period or attribute differences in predictive performance to particular covariates
or modeling choices. The comparison is nevertheless informative: it supports the full spec-
ification over simpler alternatives and shows that the stage-specific decomposition can be
retained without a substantial loss of predictive performance relative to xG.


6       Discussion
This paper develops a spatial hierarchical model for soccer shot outcomes with three succes-
sive stages: avoiding a defensive block, reaching the target, and final conversion. The goal
probability is the product of the three corresponding conditional probabilities, giving player,
team, formation, contextual, and spatial effects separate interpretations at each stage. The
EPL analysis shows that these effects can change across the shot process. Team and player
effects differ across the three stages, strong defensive blocking does not necessarily imply
strong final goal prevention, and the spatial patterns also vary by stage. Formation is most
naturally interpreted at the blocking stage, but its estimated effects are modest after adjust-
ment for team, player, location, and match context. This suggests that nominal formation

                                              35
is only a coarse measure of the defensive organization present when a shot is taken. The
three-stage model therefore retains information that is lost when blocked shots, misses, and
saves are combined into a single no-goal outcome. In practice, this decomposition could
support stage-specific evaluation rather than relying only on a single terminal goal probabil-
ity. This allows analysts to distinguish whether player or team differences arise mainly from
avoiding blocks, reaching the target, or final conversion, which can inform player assessment
and defensive analysis.
   The analysis is conditional on a shot having been taken and does not model the full pro-
cess of opportunity creation. The data also lack complete information on defender, teammate,
and goalkeeper positions and do not directly measure defensive pressure. The estimated ef-
fects should therefore be interpreted as stage-specific differences after accounting for the
other variables in the model. Player and team effects are treated as persistent across seasons
and represent average stage-specific abilities rather than season-specific form. Allowing these
effects to vary over time is a natural extension, although player-by-season effects would be
diﬀicult to estimate because many players, especially defenders and midfielders, take rela-
tively few shots and the data become still sparser at the targeting and final-conversion stages.
Freeze-frame or tracking data could provide more direct information on defensive pressure,
shooting lanes, and goalkeeper position. With richer spatial and temporal data, the model
could also be extended to study the creation of shooting lanes, defensive gaps, and shot
opportunities together with the later blocking, targeting, and conversion stages, or more
generally to complete attacking sequences.
   The predictive comparison provides a useful additional perspective. xG is designed pri-
marily to predict whether a realized shot becomes a goal, and therefore reduces blocked
shots, misses, and saves to the same terminal no-goal outcome. More generally, post-shot
prediction can be sharpened by conditioning on information close to the outcome, such as
shot placement, trajectory, or defensive configuration. Such variables may themselves reflect
player or team ability, so conditioning on them can absorb part of the effects one seeks to
understand. The proposed model instead retains the intermediate outcomes and allows us
to study where along the shot process these differences arise. Held-out prediction favors
the full hierarchical specification over the simpler models. Its performance is also close to
calibrated xG after block avoidance, and at the final-conversion stage the two methods are
nearly indistinguishable, with a slightly lower log loss for the proposed model. Thus, the
stage-specific decomposition provides richer inference without a substantial loss of predictive
performance.




                                              36
Data and code availability
The data and R code used in this paper are publicly available at GitHub. The repository
contains the processed shot-level data for the 82,598 English Premier League shots analysed
in Section 4, compiled from the worldfootballR package (Zivkovic, 2025). It also contains
the Gibbs sampler for Models B, T and G (Section 3.6), including the Rcpp implementation
of the Kolmogorov–Smirnov mixing-precision sampler, and the scripts that produce the pos-
terior summaries and figures reported in Section 4 and the Supplementary Material. The
posterior draws from the fitted models are too large for the repository and can be downloaded
from the link given in the repository’s README file.


Acknowledgements
The work is supported in part by NSF Awards DMS-2217007 and DMS-2603940.


References
Agresti, A., 2010. Analysis of Ordinal Categorical Data. 2 ed., John Wiley & Sons, Hoboken,
  NJ.

Albert, J., Glickman, M.E., Swartz, T.B., Koning, R.H. (Eds.), 2017. Handbook of statistical
  methods and analyses in sports. CRC Press.

Albert, J.H., Chib, S., 1993. Bayesian analysis of binary and polychotomous response data.
  Journal of the American Statistical Association 88, 669–679.

Besag, J., Kooperberg, C., 1995. On conditional and intrinsic autoregressions. Biometrika
  82, 733–746.

Besag, J., Mondal, D., 2005. First-order intrinsic autoregressions and the de Wijs process.
  Biometrika 92, 909–920.

Bock, R.D., Gibbons, R.D., 2021. Item response theory. John Wiley & Sons.

Che, J., Glickman, M., 2024. Athlete rating in multicompetitor games with scored outcomes
  via monotone transformations. The Annals of Applied Statistics 18, 1236–1252.

Dutta, S., Mondal, D., 2015. An h-likelihood method for spatial mixed linear models based
  on intrinsic auto-regressions. Journal of the Royal Statistical Society Series B: Statistical
  Methodology 77, 699–726.

                                              37
Fienberg, S.E., 1980. The Analysis of Cross-Classified Categorical Data. 2 ed., MIT Press,
  Cambridge, MA.

Graham, I., 2025. How to Win the Premier League: The Inside Story of Football’s Data
  Revolution. Penguin Random House.

Held, L., Holmes, C.C., 2006. Bayesian auxiliary variable models for binary and multinomial
  regression. Bayesian Analysis 1, 145 – 168.

Koopman, S.J., Lit, R., 2015. A dynamic bivariate Poisson model for analysing and forecast-
  ing match results in the English Premier League. Journal of the Royal Statistical Society
  Series A: Statistics in Society 178, 167–186.

Kovalchik, S.A., 2023. Player tracking data in sports. Annual Review of Statistics and Its
  Application 10, 677–697.

Lindgren, F., Rue, H., Lindström, J., 2011. An explicit link between Gaussian fields and
  Gaussian Markov random fields: the stochastic partial differential equation approach.
  Journal of the Royal Statistical Society Series B: Statistical Methodology 73, 423–498.

Lucey, P., Bialkowski, A., Monfort, M., Carr, P., Matthews, I., 2015. Quality vs quantity:
  Improved shot prediction in soccer using strategic features from spatiotemporal data. In
  Proceedings of 8th Annual MIT Sloan Sports Analytics Conference , 1–9.

Matheron, G., 1971. The theory of regionalised variables and its applications. Les Cahiers
  du Centre de Morphologie Mathématique 5, 212.

McCullagh, P., 2002. What is a statistical model? The Annals of Statistics 30, 1225–1310.

Miller, A., Bornn, L., Adams, R., Goldsberry, K., 2014. Factorized point process intensities:
  A spatial analysis of professional basketball, in: International Conference on Machine
  Learning, PMLR. pp. 235–243.

Mondal, D., 2015. Applying Dynkin’s isomorphism: an alternative approach to understand
  the Markov property of the de Wijs process. Bernoulli 21, 1289–1303.

Mondal, D., Chang, X., 2025. Analyzing environmental bioassays with spatial odds, risk,
  and survival probability ratio regressions. The Annals of Applied Statistics 19, 1086–1109.

Moskowitz, T., Wertheim, L.J., 2011. Scorecasting: The hidden influences behind how sports
  are played and games are won. Crown Archetype.


                                             38
Murtagh, F., Legendre, P., 2014. Ward’s hierarchical agglomerative clustering method: which
  algorithms implement Ward’s criterion? Journal of classification 31, 274–295.

Polson, N.G., Scott, J.G., Windle, J., 2013. Bayesian inference for logistic models using
  Pólya–Gamma latent variables. Journal of the American statistical Association 108, 1339–
  1349.

Rahimian, P., Mihalyi, B.M., Toka, L., 2024. In-game soccer outcome prediction with offline
  reinforcement learning. Machine Learning 113, 7393–7419.

Robberechts, P., Davis, J., 2020. How data availability affects the ability to learn good
  xG models, in: Machine Learning and Data Mining for Sports Analytics: Proceedings 7,
  Springer. pp. 17–27.

Rue, H., Held, L., 2005. Gaussian Markov random fields: theory and applications. Chapman
  and Hall/CRC.

Scholtes, A., Karakuş, O., 2024. Bayes-xG: player and position correction on expected goals
  (xG) using Bayesian hierarchical approach. Frontiers in Sports and Active Living 6.

Terner, Z., Franks, A., 2021. Modeling player and team performance in basketball. Annual
  Review of Statistics and Its Application 8, 1–23.

Understat, 2019. xG stats for teams and players from the TOP European leagues. URL:
  https://understat.com.

Zivkovic, J., 2025. worldfootballR: Extract and Clean World Football (Soccer) Data. URL:
  https://github.com/JaseZiv/worldfootballR. r package.




                                            39
Additional tables and Figures




Figure 8: Posterior distributions and hierarchical clustering of the stage-specific attacking
and defending team effects. Panels (i)–(iii), (iv)–(vi), and (vii)–(ix) correspond to Models B,
T , and G, respectively. The first and second columns display the eight teams with the
                                           S                             S
largest posterior mean attacking effects, α1,k , and defending effects, α2,j , respectively. Points
and vertical intervals denote posterior means and 95% HDIs, and the horizontal dashed
lines mark zero. The third column presents the Ward hierarchical-clustering dendrograms
obtained from the joint posterior distributions of the attacking and defending effects; the
gray dashed lines indicate the heights used to form the final clusters.




                                                40
                                                                                        S
Figure 9: Posterior means and variances of the stage-specific latent spatial fields ψu,v  . Pan-
els (i)–(ii), (iii)–(iv), and (v)–(vi) correspond to Models B, T , and G, respectively. The first
column displays posterior means, representing spatial contributions to the log odds of suc-
cess at the corresponding stage, and the second column displays posterior variances. Darker
shades indicate larger posterior means in the first column and greater posterior uncertainty
in the second. All shot locations are oriented toward the common attacking direction, with
the opponent’s goal shown at the top. Because the effects and uncertainties have different
ranges across models, each row uses its own grayscale scale.




                                               41
Figure 10: Posterior distributions of the stage- and team-specific home interaction effects.
Panels (i)–(ii), (iii)–(iv), and (v)–(vi) correspond to Models B, T , and G, respectively. The
first and second columns display the interactions associated with the attacking team, ϱS1,1,k ,
and the defending team, ϱS2,1,j , respectively. The displayed teams are those with the eight
largest posterior mean effects in each panel; points and vertical intervals denote posterior
means and 95% HDIs.




                                              42
Figure 11: Histogram of the precision parameters from model B in the main manuscript.




                                         43
Figure 12: Histogram of the precision parameters from model T in the main manuscript.




                                         44
Figure 13: Histogram of the precision parameters from model G in the main manuscript.




                                         45
Table 2: Empirical conversion rates of the top eight EPL teams between seasons 2014-15
and 2024-25. The top 8 are selected as per Section 5.1 of the main manuscript.
                                      MCI       TOT     LEI       CHE      AVL LEE            ARS       MUN
             Shots taken per match    14.06 11.52       9.31      12.17    9.46      9.83   11.56 11.24
            Goals scored per match    1.66      1.22    0.96      1.19     0.90      0.89     1.25      1.07
                Conversion rate       11.79 10.59 10.34           9.79     9.56      9.01   10.78       9.51




Table 3: Empirical conceding rates of the top eight EPL teams between seasons 2014-15 and
2023-24. The top 8 are selected as per Section 5.1 of the main manuscript.
                                       BRN      MUN TOT WOL                 SWA        SUN       ARS     BHA
           Shots conceded per match    12.50     9.21      9.35     9.91    10.99      13.27     8.58    9.71
           Goals conceded per match     0.94     0.71      0.76     0.88     0.90      0.99      0.67    0.87
                Conceding rate          7.55     7.71      8.16     8.88     8.20      7.47      7.89     8.94




Table 4: Empirical scoring percentages (in descending order) tabulated against other factors.
Numbers in the bracket signify scoring percentages.
            Variables                                        Factors
                         2024-25      2023-24     2019-20      2022-23     2018-19     2017-18       2021-22
            Seasons
                          (9.99)       (9.88)      (9.74)       (9.60)      (9.35)      (9.21)        (9.17)
                         2020-21      2016-17     2015-16      2014-15
            Seasons
                          (9.10)       (8.97)      (8.49)       (7.68)

           Away team       3-5-2      3-4-2-1      4-3-3        4-4-2      4-2-3-1      other        4-1-4-1
           formations     (9.87)      (9.81)      (9.51)       (9.44)      (9.03)       (8.68)       (8.59)

             Game           2           2+           1           0           -1           -2           -2-
           advantage     (13.34)      (12.24)     (11.02)      (8.65)      (7.71)       (7.36)       (7.03)

             Player       FWR          AM          MID          DM          DEF
            position     (12.34)      (9.43)      (7.13)       (5.92)      (5.91)

            Scoring       61-75        75+        46-60        16-30        0-15        31-45
             time         (9.57)      (9.54)      (9.18)       (9.06)      (9.05)       (8.63)

          Home/away       Home        Away
            match         (9.22)      (9.17)

                          Right        Left
           Shot type
                          (9.23)      (9.14)

                        Open-play Set-piece
            Situation
                         (9.72)    (6.88)



                                                        46
