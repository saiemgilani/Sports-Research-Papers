<!-- source: library/preprints/arXiv/2026/2026 - A PDE-Based Model of Runner Flow in Mass Participation Events - Molinari et al.pdf -->
<!-- item: https://arxiv.org/abs/2610.35206 -->
<!-- authors: Alice Molinari, Brian Block, Stephanie Stockar, Simona Sacone -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# A PDE-Based Model of Runner Flow in Mass Participation Events

                                                                A PDE-Based Model of Runner Flow in
                                                                     Mass Participation Events
                                                                    Alice Molinari ∗∗ Brian Block ∗ Stephanie Stockar ∗
                                                                                     Simona Sacone ∗∗
                                                           ∗
                                                               Department of Mechanical and Aerospace Engineering and the Center
                                                                for Automotive Research, The Ohio State University, 930 Kinnear
                                                                                Road, Columbus, OH 43212 USA.
                                                               ∗∗
                                                                  Department of Informatics, Bioengineering, Robotics, and Systems
                                                                           Engineering, University of Genova, Italy.
arXiv:2610.35206v1 [math.AP] 26 Oct 2026




                                              Abstract: This paper presents a macroscopic approach for modeling pedestrian movement. A
                                              convection-diffusion partial differential equation (PDE) is described and used to model the flow
                                              of runners along a marathon course. A marathon is a good modeling case study for human
                                              movement because the location of runners is only known in sparse locations, so an accurate
                                              model is needed to know where people are at all times. As well, marathons offer many safety
                                              and logistical problems that can be solved by modeling human movement. Data is obtained
                                              from the 2023 Columbus Marathon, and model improvements are made to include a temporally
                                              varying convection term. Results show an increase in model accuracy which can allow for better
                                              resource allocation and safety measures.

                                              Keywords: Modeling of pedestrian movement, logistic planning, model validation.

                                                    1. INTRODUCTION                                 influence of the activity pedestrians are doing, whether
                                                                                                    that is running a race, leaving a large event, or visiting
                                 Large pedestrian events such as concerts, tourist events,          a popular tourist destination (Campanella et al., 2014;
                                 and road running races can cause severe pedestrian con-            Hoogendoorn and Bovy, 2004). While microscopic mod-
                                 gestion and lead to safety problems. The Boston Marathon           els accurately replicate pedestrian movement, they often
                                 bomb attack in 2013 provides a striking example of how             suffer from high computational costs (Duives et al., 2013).
                                 crucial the management of large-scale events is and how            Instead, pedestrian movement can be modeled as a flow
                                 public safety can be significantly improved by understand-         of people along a route, or numerous routes, as is done
                                 ing and controlling the dynamics of crowd movement (Ro-            in macroscopic partial differential equation (PDE) models
                                 driguez et al., 2014). As well, logistical challenges can arise    (Shiwakoti et al., 2008). Macroscopic models were first
                                 in less severe scenarios such as tourist season in Cinque          introduced in Henderson (1971) where pedestrian move-
                                 Terre, where large numbers of people disembark from                ment equations were derived from fluid flow. This model
                                 trains at very small stations, often leading to congestion         allowed for pedestrians to choose their own speed, but
                                 and delays (del Cacho Estil-les et al., 2023).                     suffered from the assumption that the crowd was consid-
                                 In order to model pedestrian movement and flows in                 ered homogeneous. Another approach in Helbing (1998),
                                 large events two types of models are used, microscopic             based on fluid principles, allowed pedestrians to chose their
                                 and macroscopic. In microscopic models, the focus is on            own desired speed. These fluid dynamic models, though,
                                 individual movement among a crowd, with the move-                  suffered in that they were only applicable in high density
                                 ment being modeled by an ordinary differential equations           scenarios (Hughes, 2002). Other macroscopic models, such
                                 (ODEs) (Duives et al., 2013). One common type of micro-            as that presented in Colombo and Rosini (2005), aimed at
                                 scopic pedestrian model is the cellular automaton model            modeling specific panic scenarios, which again were high
                                 in which movement decisions for individuals are based              density events.
                                 on the state of neighboring cells (Blue and Adler, 1998)           This paper presents a novel macroscopic approach for
                                 and the speed at which pedestrians move can be modeled             modeling the flow of pedestrians, specifically along a
                                 via a probability distribution (Song et al., 2005). Another        marathon course. Every year in the USA, around 1000
                                 microscopic model is the social force model (Helbing et al.,       marathons take place, some of them involving a large num-
                                 2005; Helbing and Molnár, 1995) which uses attractive and         ber of participants, such as the New York City Marathon
                                 repulsive effects to determine pedestrian behavior. Social         that had 55,529 participants in 2024 (New York Road
                                 force models have also been extended to incorporate the            Runners, 2024), which makes marathons a great case
                                 ⋆ This material is based upon work supported by NSF CAREER
                                                                                                    study for model development. The model developed here
                                                                                                    is an improvement upon the model in (Rodriguez et al.,
                                 Award 2042354. The authors gratefully acknowledge Darris Black-
                                                                                                    2014), which is a convection-diffusion PDE which captures
                                 ford, Race Director, and the Columbus Nationwide Children’s Hos-
                                 pital Marathon for providing the data used in this study.
                                                                                                    both the forward movement of the runners as well as the

dispersion of runners throughout the race. The improved          tions of space only. The first term in Eq. (2), −D(x) ∂ρ(x,t)
                                                                                                                          ∂x ,
model uses both time and space dependent mean speed to           represents diffusion, capturing the spreading of runners
describe runner movement as well as develops a method            from high- to low-density regions due to variability in
for determining the dispersion of runners. Often times,
                                                                 individual speeds. Specifically, if ∂ρ(x,t)
                                                                                                       ∂x    > 0, the diffusion
data is not available for the entire marathon course, just
                                                                 term is negative, reducing the flow as density increases
at certain checkpoints along the course, so being able
                                                                 along the course. This reflects the natural behavior of
to accurately model runner flow in parts of the course
                                                                 participants that avoid moving toward crowded areas and
that don’t have data is paramount for safety and resource
                                                                 tend to spread out where the density is lower. The extreme
allocation. For example, it could be possible to predict
                                                                 cases are: D(x) = +∞ where people are completely dis-
critical times at each aid station, enabling the optimal
                                                                 persed and D(x) = 0 where people all move in one pack
assignment of volunteer tasks. Or, knowing when the last
                                                                 at the same velocity as if they were one single body.
runners will pass through specific roads could allow for
them to be reopened earlier and would provide a more             The second term, v(x)ρ(x, t), describes the movement of
accurate timetable. Additionally, choke points could be          people toward the finish line with a certain speed. It
identified along the course where runners tend to crowd          describes the organized motion of the group, as opposed
up, and a course reroute could be advised to alleviate this.     to the random spreading captured by the diffusion term.
                                                                 Regions where either the speed or the density is higher
This paper is organized as follows. Section 2 presents the
                                                                 contribute to a greater flow of participants.
convection-diffusion model used. Section 3 showcases the
available data from the 2023 Columbus Marathon used to           The complete set of equations is obtained by substituting
validate the model. Then, Section 4 presents the results of      Eq. (2) into Eq. (1)
the base model, with a temporally constant mean speed               ∂ρ(x, t)     ∂
                                                                                    
                                                                                          ∂ρ(x, t)
                                                                                                    
                                                                                                          ∂
for the convection term. Finally, Section 5 presents an                      =       D(x)              −    (v(x)ρ(x, t)) (3)
                                                                      ∂t        ∂x           ∂x          ∂x
updated calculation for the convection term that includes
a variably changing mean speed to incorporate runner             The model is then simplified assuming that the parameters
slow down and different classes of runners, such as elite        D(x) and v(x) are piecewise constant since data is only
marathoners and average, everyday runners.                       taken at every checkpoint along the course
                                                                           ∂ρ(x, t)        ∂ 2 ρ(x, t)        ∂ρ(x, t)
    2. CONVECTION DIFFUSION PEDESTRIAN                                              = D(x)             − v(x)             (4)
                                                                             ∂t                ∂x2              ∂x
                  MODEL
                                                                 For completeness, both initial and boundary conditions
Given that a marathon course is inherently unidirectional,       for Eq. (3) must be defined. The initial condition at t = 0,
a one-dimensional model is used. The model is formulated         which is the beginning of the race, is defined as an empty
as a conservation equation:                                      course
                    ∂ρ(x, t)      ∂J(x, t)                                               ρ(x, 0) = 0                      (5)
                              =−                           (1)   The boundary condition at the beginning of the course
                      ∂t             ∂x
where x ∈ [0, d] and t ∈ [0, T ] denote distance and             x = 0 is
time, respectively, ρ(x, t) is the density, and J(x, t) is the                              ∂ρ(0, t)
                                                                             J0 (t) = −D(0)          + v(0)ρ(0, t)        (6)
flow. This model describes pedestrian movement as the                                           ∂x
combination of two different effects, convective transport       where J0 (t) ∈ R≥0 is the feed rate. The feed rate describes
and diffusion transport. Marathon dynamics can be seen as        how runners enter the course after the starting gun and is
particles moving forward, however, rather than modeling          examined in the next section. At the end of the course, an
the dynamics of individual particles, this model describes       open boundary condition is imposed
the dynamics of the whole runner pack. In this way, similar                            ∂ρ(x, t)
to the macroscale description of particle dynamics with                                              =0                   (7)
                                                                                         ∂x      x=L
Fokker–Planck equations (Rodriguez et al., 2014), the
spatial and temporal changes of runner density will be           allowing runners to freely exit once they reach the finish
considered instead.                                              line.

Convection is the mass transfer as a result of the bulk          To solve Eq. (3), the model is first non-dimensionalized
motion of a fluid, or the mass transport due to the average      and then discretized using the Crank–Nicolson method, a
velocity of all molecules. In the case of the marathon,          second-order finite difference scheme in time. The variables
runners move at a certain velocity to reach the finish           are non-dimensionalized to ensure appropriate scaling over
line causing the convective effects. Diffusion represents        the full course length. Specifically, time t is scaled by
the spreading of a non-uniform concentration toward a            the final time T , space x by the course length L, and
more uniform distribution over time. In a marathon this is       ρ and J by # runners
                                                                                    L      and # runners
                                                                                                   T ·60 , respectively. These
caused by runners having different fitness levels causing        transformations define the dimensionless variables τ , χ,
them to slow down as the race progresses. The flow               ϱ, and ζ. Substituting these new variables into Eq. (4)
relationship, taking into account convective and diffusion       and isolating the term of the time derivative, the non-
terms, can then be written as                                    dimensional convection-diffusion model is
                            ∂ρ(x, t)                                     ∂ϱ                  ∂2ϱ              ∂ϱ
          J(x, t) = −D(x)            + v(x)ρ(x, t)       (2)                (χ, τ ) = δ(χ) 2 (χ, τ ) − ω(χ) (χ, τ )        (8)
                              ∂x                                         ∂τ                 ∂χ                ∂χ
where D(x) is the diffusion coefficient and v(x) is the mean                       ∂ϱ(0, τ )         ∂ϱ
speed. These parameters are initially assumed to be func-                  −δ(0)              + ω(0) (0, τ ) = ζ(τ )       (9)
                                                                                      ∂χ             ∂χ

                            ∂ϱ(χ, τ )
                         lim          =0                         (10)
                        χ→1   ∂χ
                          ϱ(χ, 0) = 0                            (11)
where δ(χ) = D(χ) LT2 is the nondimensionalized diffusion
term and ω(χ) = v(χ) TL is the nondimensionalized speed.
To apply the Crank–Nicolson method, the continuous                       Fig. 1. Sample of the Columbus Marathon datasets with
model must be discretized in both time and space. This                        runner times at multiple checkpoints.
involves introducing a temporal grid with time steps of size                            
                                                                              1     δ(1)
∆τ and a spatial grid with steps of size ∆χ.The Crank-                           +         ϱ(1, τ + ∆τ )+
Nicolson method approximates the derivative of a given                       ∆τ     ∆χ2
                                                                                   
variable ϱ with respect to τ with differences as follows:                      δ(1)
                                                                             −        ϱ(1 − ∆χ, τ + ∆τ )                        (18)
       ∂ϱ         1        ϱ(χ, τ + ∆τ ) − ϱ(χ, τ )                            ∆χ2
          (χ, τ + ∆τ ) ≈                               (12)                                                  
       ∂τ         2                  ∆τ                                          1     δ(1)                δ(1)
                                                                           =        −     2
                                                                                              ϱ(1, τ ) + −        ϱ(1 − ∆χ, τ )
This approximation is equivalent to assuming that the                           ∆τ     ∆χ                  ∆χ2
value of ϱ at τ + 12 ∆τ corresponds to the average of its
values at τ and τ + ∆τ . In this method the interior nodes               After discretizing the interior nodes and applying the
and boundary nodes are calculated differently. For interior              boundary conditions, the resulting equations are assem-
nodes, the derivative with respect to χ is approximated via              bled into a tridiagonal matrix system. This system is
a central difference formula                                             solved using a direct Gauss–Jordan elimination method,
    ∂ϱ     ϱ χ + ∆χ, τ + 12 ∆τ − ϱ χ − ∆χ, τ + 21 ∆τ
                                                                       which applies forward elimination to obtain an upper
        =                                                                triangular system, followed by back substitution to solve
    ∂χ                          2∆χ                                      from the last equation to the first.
                                                       (13)
Then, the second spatial derivative of ϱ with respect to χ                                  3. DATA ANALYSIS
in the interior nodes is computed in τ + 12 ∆τ as
            ϱ χ + ∆χ, τ + 21 ∆τ
                                 
    ∂2ϱ                                                                  The data provided comes from the 2023 Columbus
        =                                                                Marathon (MTEC Results, 2023). The data includes bi-
   ∂χ2              ∆χ2
                                                      (14)              ographical data as well as race specific data such as chip
           ϱ χ − ∆χ, τ + 21 ∆τ       2ϱ χ, τ + 12 ∆τ
                                
        +                          −                                     start time, time to cross race checkpoints, and finish time
                    ∆χ2                    ∆χ2                           for the 2967 runners. The chip start time measures when
                                                                         a runner crosses the start line and the race checkpoints
At the boundaries it is not possible to use the central                  occur at 7 km, 15 km, 13.1 m (21.1 km), and 20 m (32.2
difference formula, so a Taylor series expansion at each                 km). An example set of data is shown in Fig. 1
boundary is used. At χ = 0, a forward Taylor series
expansion is used, which results in                                      The time at which each runner arrives at the race check-
               ∂ϱ              1                                         points is shown in Fig. 2 which presents five lines, one for
                   (0, τ ) =      (ω(0)ϱ(0, τ ) − ζ(t))           (15)   each checkpoint and the finish line. The fastest runners
               ∂χ            δ(0)                                        arrive at the first check-point in less than 30 minutes and
       ∂2ϱ                                                               finish the race in less than 2.5 hours, while it takes the
                                                
                            2           ω(0)∆χ
             (0, τ ) = −          1+                ϱ(0, τ )             slowest runners close to 7 hours to finish. At 7 km, the
       ∂χ2                 ∆χ2            δ(0)
                                                                  (16)   gap between the first runner and the last one is about
                          2                2
                     +       ϱ(1, τ ) +       ζ(τ )                      forty minutes, while at the finish line this value increases to
                        ∆χ2              ∆χ2                             more than four hours. From the halfway point to 20 miles,
Combining all equations for the boundary at χ = 0                        the slower runners start to fatigue, a phenomenon known
and computing some substitutions, the Crank-Nicholson                    as ’hitting the wall’ in which runners begin to exhaust
update is                                                                physiologic carbohydrate reserves and start to slow down
                                                            ω(0)2        Rapoport (2010). This behavior is an important factor for
                                                               
                        1             ω(0)∆χ δ(0)
    ϱ(0, τ + ∆τ )           + 1+                        +                the model to capture.
                       ∆τ               δ(0)     ∆χ2        2δ(0)
                                                                         The flow and density are calculated from the provided data
                                      
                              δ(∆χ)
    + ϱ(∆χ, τ + ∆τ ) −                   =                               as
                                ∆χ2
                                                                                       N (x, t; ∆t)                N (x, t; ∆x)
                                                    ω(0)2
                                                        
                1             ω(0)∆χ δ(0)                                   J(x, t) =               ,    ρ(x, t) =                  (19)
    ϱ(0, τ )        + 1+                        +                                          ∆t                           ∆x
               ∆τ               δ(0)       ∆χ2      2δ(0)
                                                                     where J(x, t) is the flow of runners crossing position x
                       δ(∆χ)               2δ(0) ω(0)                    at time t, N (x, t; ∆t) is the number of runners crossing
    + ϱ(∆χ, t) −                 + ζ(t)          +
                        ∆χ2                ∆χ2       δ(0)                x within the interval time [t, t + ∆t], and N (x, t; ∆x)
                                                                  (17)   represents the number of runners that move in the space
where all terms for τ + ∆τ are on the left-hand side.                    interval [x, x + ∆x] at time t. The space interval ∆x is
Following a similar approach, it is now possible to obtain               not constant, but is calculated as the difference between
the equation for ϱ(1, τ ), the boundary condition at the end             consecutive checkpoints. The boundary condition at x = 0,
of the course, but this time using a backward Taylor series              or the feed rate J0 (t), is shown in Fig. 3. Fig. 3 also shows
expansion. The Crank-Nicholson update at χ = 1 is thus                   the cumulative number of runners entering the course.

                                                               Fig. 4. Mean runner speed as a function of course distance.
                                                               the faster half marathon runners who are finishing, since
Fig. 2. Runner arrival times at each checkpoint.               both races occur on the same course.
                                                               The diffusion coefficient D(x) is the second parameter of
                                                               the model that is used to represent diffusion transport.
                                                               As with the mean speed, this parameter is a function of
                                                               space, but conversely to the mean speed it is expected
                                                               to be increasing in space because as the marathon goes on
                                                               the runners spread more along the race course due to their
                                                               different velocities and aerobic capacities. The diffusivity
                                                               is described by the following equation
                                                                                       v(x)ρ(x, t) − J(x, t)
                                                                               D(x) =         ∂ρ(x,t)
                                                                                                                       (21)
                                                                                                 ∂x
                                                               It is not possible to find the diffusion directly from Eq. (21)
                                                               with the available data; therefore, a parameter identifi-
                                                               cation algorithm is used which finds the diffusivity that
Fig. 3. Cumulative number of runners and corresponding         minimizes the error between the real flow and the flow
     feed rate at the race start.                              generated with the model. The algorithm used is called
                                                               Particle Swarm Optimization (PSO), as described in (JE
The line in the top plot assumes an S-shape, creating
                                                               and Eberhart, 1995). The function used for diffusivity is
two waves, separated by 3 minutes. This is done by the
                                                               a replication of the diffusivity shown in (Rodriguez et al.,
race organizers to reduce congestion along the course. The
                                                               2014), representing the diffusion coefficient of the Chicago
first wave corresponds to about two-thirds of the total
                                                               Marathon. The function is as follows:
number of runners. All runners enter the race in less than
20 minutes.                                                                    D(x) = p1 + p2 tanh(p3 (x − p4 ))          (22)
                                                               Here p1 , p2 , p3 , and p4 are the parameters to be found. The
              4. BASE MODEL RESULTS                            PSO algorithm aims to minimize the root mean square
                                                               error (RMSE)
The mean speed of the runner pack is an important param-
                                                                                               v
                                                                                               u    T
eter of the model which represents convection transport.                                       u1 X
                                                                                    RMSE =     t       e(tj )2            (23)
The mean speed, v(x) is first calculated as only a function                                      T j=1
of space. The speed of each runner at each checkpoint is
calculated as                                                  where
                             djn − din                                              ei (tj ) = Ji (tj ) − Jˆi (tj )    (24)
                     vijn =                            (20)
                             tjn − tin                         and the index i represents the different checkpoints and
where the index i represents a checkpoint and j represents     j represents the different instants in time. Ji (tj ) is the
the following one, and the index n indicates the number of     real flow that crosses the checkpoint i at the instant j
the runner. In Eq. (20), djn is the distance in kilometers     and Jˆi (tj ) is the corresponding estimated flow from the
that corresponds to the checkpoint j, din is the distance in   model. This results in Fig. 5 where, as expected, D(x) is
kilometers that corresponds to the checkpoint i, tjn is the    an increasing function of space, which is consistent with
time after which the runner n is at the checkpoint j, tin is   what has been observed in the previous analysis. This is
the time after which the runner n is at the checkpoint i,      due to the fact that runners disperse along the race course.
and vijn is the speed of the runner n between i and j.
                                                               The comparison of flow rates at each checkpoint and the
After calculating all the velocities of all runners, the       finish line for the real data and model is shown in Fig. 6.
average over all runners is computed, and a vector of five     The model captures the main trends in the data, including
points is obtained, one for each spatial interval. Fig. 4      the temporal spreading of flow at each checkpoint as
shows the mean speed of runners as a function of space. As     runners disperse over time. Specifically, the curves tend to
expected, the mean speed is a mostly decreasing function       spread over time at each checkpoint due to the fact that
of space, except for the interval between 15 km and 13.1       at the beginning the participants run relatively together
miles. This is due to marathon runners being influenced by     until they begin to spread out as they tire. The peaks

                                                                          Table 1. Mean times at each checkpoint.

                                                                   Checkpoint   Real Data [hr]   Model [hr]     ∆%      RMSE
                                                                   7 km            0.7339         0.7503      -2.2339   11.27
                                                                   15 km           1.5211         1.5174      0.2460     6.57
                                                                   13.1 miles      2.1113         2.1061      0.2460     6.11
                                                                   20 miles        3.2704         3.2043      2.0203     4.61
                                                                   Finish          4.3462         4.1562      4.3714     3.94




Fig. 5. Diffusivity as a function of course distance.




                                                                 Fig. 7. Mean runner speed as a function of space and time.
                                                                            5. IMPROVED MODEL RESULTS

                                                                 In this section, instead of a spatially varying mean speed,
Fig. 6. Measured and modeled flow rates at each check-           v(x), the model is extended to incorporate also a tempo-
     point using the constant speed model.                       rally varying mean speed, v(x, t). Intuitively, mean speed
                                                                 varies over both time and distance as runners passing
indicate the average arrival time of the main group of           through earlier in the race will be faster and shouldn’t
runners at each checkpoint. This time is important for           influence the mean speed of the following runners. This
race organizers as it lets them know when the majority of        effect is know as hitting the wall (Buman et al., 2009;
runners have crossed a checkpoint so that they can better        Rapoport, 2010) and is caused by runners’ previous train-
allocate volunteers or begin to open up closed roads along       ing and nutrition. In the former approach in the previous
the route.                                                       section, the mean speed was averaged over all runners, but
Table 1 compares average checkpoint times from data and          this results in an underestimation of the lead runners and
model. The values in the first column are calculated using       an overestimation of the speed of the runners at the back.
the arithmetic mean:                                             In order to implement the new mean speed function, that
                                   N
                               1 X                               is v(x, t), which varies over space and time, a time interval
              Mean Timei =           tji ∀i           (25)       must be defined which in this case is ∆t = 1 h. Then, the
                               N j=1
                                                                 approach consists of ordering from the fastest runner to
where i is the index of the checkpoint, j is the index of        the slowest each column of the dataset containing the time
the runner, N is the total number of runners, and tji is         after which each runner reaches each checkpoint. Once
the time after the gunshot at which the runner j reaches         the columns are sorted, runners are separated into groups
the checkpoint i. The second column is computed from the         based on the hour in which they reach each checkpoint.
model results using a weighted average, where the flow acts      The mean speed is determined by computing the average
as a weight                                                      of the velocities of the runners in each group.
                                  PT
                                    t=1 Jit · tt                 Fig. 7 shows the new mean speed function, where the x-
           Mean Time Modeli = P       T
                                                  ∀i      (26)   axis is the distance of the race in kilometers, and the y-
                                      t=1 Jit                    axis is still the mean speed in km/h. This graph shows
where t is the index of the discrete time step, T is the total   seven different curves, one for each hour of the race. The
number of time steps in the model, Jit is the modeled flow       plots go to zero where no one is running. For example,
at checkpoint i and at time t, and tt is the time elapsed        no runner runs more than about 20 km in the first hour.
since the gunshot at step t. The percentage difference is        The second hour is the most spread function, where some
then computed as:                                                people have already ran 35 kilometers, and some others
            Mean Timei − Mean Time Modeli                        are still running at the tenth kilometer.
    ∆%i =                                        · 100    (27)
                        Mean Timei                               Earlier runners exhibit higher mean speeds, while later
The model overestimates the time to cross the first check-       groups reflect fatigue effects. In addition, fast runners
point as shown in Table 1, but in the back half of the race      finish the race within the first 2.5 hours, so they are no
the error grows to an almost 4.4% underestimation of the         longer considered in the computation of the mean speed.
finishing time.                                                  Once the new mean speed is found, it is possible to use it

                                                                                      REFERENCES
                                                                Blue, V.J. and Adler, J.L. (1998). Emergent fundamental
                                                                  pedestrian flows from cellular automata microsimula-
                                                                  tion. Transportation Research Record, 1644(1), 29–36.
                                                                Buman, M.P., Brewer, B.W., and Cornelius, A.E. (2009).
                                                                  A discrete-time hazard model of hitting the wall in
                                                                  recreational marathon runners. Psychology of Sport and
                                                                  Exercise, 10, 662–666.
                                                                Campanella, M., Hoogendoorn, S., and Daamen, W.
                                                                  (2014). The nomad model: Theory, developments and
                                                                  applications. Transportation Research Procedia, 2, 462–
                                                                  467.
                                                                Colombo, R. and Rosini, M. (2005). Pedestrian flows
Fig. 8. Measured and modeled flow rates at each check-            and non-classical shocks. Math. Methods Appl. Sci., 28,
     point using the time-varying speed model.                    1553–1567.
                                                                del Cacho Estil-les, M.A., Bersani, C., Sacile, R., and Zero,
as an input to the model, where at each hour a different          E. (2023). Optimal travel planning of short stays in mass
mean speed vector is chosen. Fig. 8 shows the resulting           tourist destinations. IEEE Access, 11, 89152 – 89163.
modeled flow rate at each checkpoint, compared against          Duives, D.C., Daamen, W., and Hoogendoorn, S.P.
the data. As in Fig. 6, the model represents the data well.       (2013). State-of-the-art crowd motion simulation mod-
                                                                  els. Transportation Research Part C: Emerging Tech-
                                                                  nologies, 37, 193–209.
As shown in Table 2, the improved model provides a              Helbing, D. (1998). A fluid dynamic model for the
more accurate estimate of the average runner. In the              movement of pedestrians. Complex Systems, 6, 391–415.
first checkpoint the error is decreased by roughly 2% and       Helbing, D., Buzna, L., Johansson, A., and Werner, T.
the average finishing time error is also decreased by 2%.         (2005). Self-organized pedestrian crowd dynamics: Ex-
For the other checkpoints, the new model estimates the            periments, simulations, and design solutions. Trans-
average crossing time almost exactly.                             portation Science, 39(1), 1–24.
      Table 2. Time comparison at every checkpoint              Helbing, D. and Molnár, P. (1995). Social force model for
                using variable mean speed.                        pedestrian dynamics. Phys. Rev. E, 51, 4282–4286.
                                                                Henderson, L.F. (1971). The statistics of crowd fluids.
  Checkpoint   Real Data [hr]   Model [hr]    ∆%      RMSE        Nature, 229, 381–383.
  7 km            0.7339         0.7296      0.5889   12.31     Hoogendoorn, S. and Bovy, P. (2004). Pedestrian route-
  15 km           1.5211         1.5120      0.6012    7.01       choice and activity scheduling theory and models.
  13.1 miles      2.1113         2.1104      0.0408    6.19       Transportation Research Part B: Methodological, 38(2),
  20 miles        3.2704         3.2679      0.0749    5.05       169–190.
  Finish          4.3462         4.2433      2.3670    4.61     Hughes, R.L. (2002). A continuum theory for the flow of
                                                                  pedestrians. Transportation Research Part B: Method-
                                                                  ological, 36(6), 507–535.
                                                                JE, K. and Eberhart (1995). Particle swarm optimization.
                    6. CONCLUSION
                                                                  In Proceedings of the IEEE International Conference on
                                                                  Neural Networks, volume 4, 1942–1945.
This paper presented a way of modeling flow during a mass       MTEC Results (2023). Nationwide children’s hospital
event, such as a city marathon. First, a PDE model of             columbus marathon 2023 results. www.mtecresults.
pedestrian flow was presented and then real world data            com/event/show/5003/2023_Columbus_Marathon.
was taken from the Columbus Marathon and analyzed.              New York Road Runners (2024). Tcs new york city
This data was then used to validate the base model.               marathon 2024 results. https://results.nyrr.org/
Finally, model improvements were made by defining a               event/M2024/finishers.
spatially and temporally varying mean speed to better           Rapoport, B.I. (2010). Metabolic factors limiting per-
capture the characteristics of the event, such as runners         formance in marathon runners. PLoS Computational
slowing down as they get towards the end of the race.             Biology, 6(10).
The improvements to the mean speed calculation were             Rodriguez, E., Espinosa-Paredes, G., and Alvarez-
able to better model the movement of runners along the            Ramirez, J. (2014). Convection–diffusion effects in
course, reducing average time to reach checkpoints along          marathon race dynamics. Physica A: Statistical Me-
the course by up to 2%.                                           chanics and its Applications, 393, 498–507.
Future work will look at using this model to reduce areas       Shiwakoti, N., Sarvi, M., and Rose, G. (2008). Mod-
of high runner density along the course, to analyze the           elling pedestrian behaviour under emergency conditions:
impact of changing how runners start the race, and to             State-of-the-art and future directions. 31st Australasian
better plan the assignment of aid stations and resources          Transport Research Forum, ATRF 2008, 457–473.
along the course. As well, this approach will be extended       Song, Weiguo, Yu, Yanfei, Fan, Weicheng, Zhang, and
to model other large events such as concerts, fairs, parades,     Heping (2005). A cellular automata evacuation model
and festivals such that organizers can create better plans        considering friction and repulsion. Science in China Ser.
for crowd control and safe evacuation.                            E Engineering & Materials Science, 48, 403–413.
