<!-- source: library/preprints/arXiv/2026/2026 - New perspectives for the fitness fatigue model how to revisit questions about the science of sports training from the perspective of systems - Montmain et al.pdf -->
<!-- item: https://arxiv.org/abs/2609.26506 -->
<!-- authors: Jacky Montmain, Pierre Couturier, Gérard Dray -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-27; equations, tables and figures are NOT preserved - consult the PDF for those -->

# New perspectives for the fitness fatigue model: how to revisit questions about the science of sports training from the perspective of systems control theory

 New perspectives for the fitness fatigue model:
  how to revisit questions about the science of
 sports training from the perspective of systems
                  control theory
                              Jacky Montmain1, Pierre Couturier1, Gérard Dray2
                                      1 SyCoIA,   IMT Mines Ales, France
                          jacky.montmain@mines-ales.fr, pierre.couturier@mines-ales.fr
                2 EuroMov Digital Health in Motion, Univ Montpellier, IMT Mines Ales, Ales, France

                                             gerard.dray@mines-ales.fr



Keywords : Fitness-Fatigue model, Banister's model, Sport performance, Optimization of sports
training, Control theory.


Abstract. The Fitness-Fatigue model (FFM) was initially designed to gain a better physiological
understanding of the impact of training loads on sports performance. For almost 50 years, simulations
have been compared with the observed response of sports performance to training loads.
Understanding the relationship between training load and performance should have answered some
fundamental questions for the physical trainer or sports coach: 1/ how to define the best training to
achieve a performance without exhausting an athlete or how to achieve a performance in a limited
time; 2/ how to assess the athlete’s fatigue and fitness reliably to better understand his performance;
3/ how to prevent the risk of injury. But this was not the case. Studies dedicated to the FFM have been
limited to improving somewhat on Banister's initial model without really taking the necessary step
back to take advantage of the mathematical framework offered by the state representation, the
implicit formalism underlying the FFM. The idea behind this research strategy is that having a valid and
accurate model makes it easy to address previous questions through simulation: multiple training
scenarios can be simulated until the ideal scenario for a given training question is identified. The main
drawback to this approach is the combinatorial nature of the exercise. This paper is not discussing the
relevance of the model, but how to use it. The state representation makes it possible to study the
controllability, observability and diagnosability of a system (i.e, the athlete) and thus to formally
answer the three previous practical questions. It can be considered that sports science studies have
missed the richness of the FFM model. Artificial learning approaches are increasingly preferred to the
FFM model because they are supposed to better capture observation. However, in the light of the state
representation, the FFM model could still be extended naturally while remaining mathematically
interpretable, offering mathematical tools to estimate the state of the athlete, and to define the most
adequate training and prevent the risk of injury. This article does not aim to solve the question of
optimal training in practice, for that it would need to be validated by specialists in physiology and
sports science, it just proposes to take a fresh look at training issues and to demystify the mathematical
formalism adopted by Banister.



    1. Introduction
In this paper, the point is not to approve or deny Banister's model (Banister et al., 1975; 1985; 1999;
Calvert et al., 1976), but to illustrate what should be done with the tools of process control theory if

one is able to relate loads and performance by means of a state representation. We are not discussing
the relevance of the model, but how to use it. By fitness-fatigue model FFM we mean the original
Banister model and the variants that have developed from it over several decades (Busso et al., 1990,
1992,1994, 2002; Clarke et al., 2013; Piatrikova et al., 2021). Many application studies (Gouba et al.,
2013) and very exhaustive reviews have recently been published (Hemingway, 2021; Hemingway et
al., 2021; Swinton et al., 2021). Subsequent studies have too often focused on the recurrence
equations of the FFM model alone, introducing pure delays or some interaction between fatigue and
fitness to better approximate observed behaviour. The FFM could have yet answered some
fundamental practical questions: 1/ how to define the best training to achieve a performance without
exhausting an athlete or how to achieve a performance in a limited time; 2/ how to assess the athlete’s
fatigue and fitness reliably; 3/ how to prevent the risk of injury or any abnormal behaviors.
Nevertheless, researchers seem to have been blinded by this race for validation and have locked
themselves into the straitjacket of the equation of the physiological model (equation 1). Few of these
studies have finally taken the necessary step back to place this 1975 model in the formalism of the
state representation (Swinton et al., 2021). This is undoubtedly a regrettable trend because by
abandoning some of the physiological interpretation of the initial model, richer models could have
been constructed, albeit at the expense of the physiological interpretation, but more precise and
nevertheless mathematically interpretable. Indeed, in Banister's original model, the physiologically
interpretable transfer function is the difference of two first orders which, with the time constants and
gains envisaged in practice for the domain, gives a second order system with no phase minimum.

Example 1: The original Banister’s model. The variation in performance over time P(t ) = P(t ) − P *
is the normalized difference (introduction of gains k g , kh ) of the convolution products ( * ) of the load
 ( t ) with fitness function g (t ) and the load with fatigue function h(t ) :

                                                                         −
                                                                            g
                                                                              t     t  −
                                                                                          ( t −u )
                                                                                             
                                                     g (t ) =  (t ) * e       =  e g  (u )du
                                                                                 u =0
 P(t ) = P(t ) − P* = k g .g (t ) − kh .h(t ) with                         t           ( t −u )
                                                                                                     (1)
                                                                                   t
                                                                        −             −

                                                    h(t ) =  (t ) * e
                                                                            h
                                                                                =  e  h  (u )du
                                                                                u =0




                                  Fig. 1. Response to a train of charge doses
Throughout this study, this original FFM will be used as an illustration, but as mentionned above, it can
be replaced by any other linear dynamic model. In addition, it is also possible to move away from the

SISO (single input - single output, here charge and performance) model towards MIMO (multiple input
- multiple output) model in order to no longer have to reduce the load and performance to a unique
signal each (several types of training loads and various performance measures could be envisaged
without further difficulty). Thus, the state representation could have opened up new horizons in terms
of controllability and diagnosability for coaches and physical trainers. This study tries to give a new
scope to the historical FFM.
The objective of this study is to show the functionalities offered by the algebraic formalism of the FFM
model, which can be enriched at will by the state representation to better match the observation. The
FFM model was originally designed to capture physiological behaviour (Hellard et al., 2006). The
interpretability of the model took precedence over accuracy. Most of the time the FFM model is used
in simulation to show that the model tracks well the performance associated with a given training.
Trying to determine the training that would achieve a performance over a given time interval or
minimize the fatigue of an athlete or the energy of the load signal requires testing multiple inputs until
the one that satisfies the coach's or trainer's objective is found. Seen in this light, the problem of
identifying the best training seems to be an insoluble combinatorial search problem. However,
Banister's model, which is based on the mathematical concept of state representation, avoids this
pitfall and offers many other possibilities than simple simulation! This is what we propose to show in
this paper.
Today, sports researchers prefer models derived from machine learning to better match observations
of sports performance (Imbach et al., 2022). However, these models are difficult to interpret and
therefore do not lend themselves easily to the definition of adaptive training that is sensitive to the
context or to the athlete's state of fitness. Moreover, machine learning models require large amounts
of data before they can become effective simulation tools. This study shows that the state
representation used by specialists in process control would also make it possible to generalise and
render more faithful the FFM simulations of performance while offering effective tools for adapting
training to the state of the athlete, diagnosing risks of injury or correcting the uncertainties of
measurements.
Extensions of FFM models via state representation would allow:
    •   to propose two different visions of time in modelling, discrete time and continuous time, to
        show how one switches from a recurrence equation to a transfer function in z (z-transform)
        or in p (Laplace transform). This study should allow to demystify and understand the origin of
        the Banister model and to take a step back to imagine more complex models if necessary
        according to the same modelling principles
        → generalization of the FFM to any linear dynamic model through the state representation in
        continuous or discrete time;
    •   to show how to calculate the parameters of a linear dynamic model with a simple least squares
        algorithm and few training points. The identification of the model is thus an infinitely less
        demanding process than the algorithms of machine learning
        → frugal identification of linear dynamic models based on a simple least squares algorithm;
    •   to show how to construct an observer of the state of a system when one has a linear dynamic
        model and measurements. Fatigue and fitness are not measured quantities, the observer
        makes it possible to estimate them in real time thanks to the dynamic model and consequently
        to compute the best training load in order the performance to progress according to the
        trainer’s objectives
        → reliable estimation of the athlete's fatigue and fitness without assumption on the initial
        values;
    •   to show how the training load can be adapted to the athlete's physical condition to achieve a
        given level of performance by optimising a given energy criterion or by taking into account the
        athlete's condition, i.e., fatigue and fitness. This study should show how training can be defined

        according to criteria such as minimising the training load or the athlete's fatigue, how reducing
        the response time to reach a stable performance faster or according to specifications on the
        dynamics of the evolution of the performance
        → state feedback control, optimal control and pole placement control to define the best
        training according to the athlete's form and fatigue;
    •   to show how to generate analytical redundancy relationships involving the available measures
        to detect anomalies in the athlete's behaviour at an early stage and thus prevent unwanted
        events such as the risk of injury
        → analytical redundancy relationships are virtual sensors dedicated to fault detection and
        isolation to prevent injuries;
    •   to show how to incorporate model or measurement uncertainties into the model
        → a Kalman filter allows to correct the measurement uncertainties to reliably follow the
        athlete's behavior.


The highlights of this study could be summarized as follows:

    •   to demystify the FFM by introducing a mathematical formalisation based on state space
        representation and linear process control;
    •   to analyse the question of finding the optimal training as a control problem;
    •   more generally, to open up new perspectives on the use of the FFM by formalising sports
        science issues in terms of mathematical problems of control theory.
The following table summarises the contribution of this study and announces the formalisation that
will be used later in this study to transcribe problems from training science into mathematical
problems of control theory:




Before sport science researchers abandoned the FFM model, our study aims on the one hand to explain
that while remaining in the same formalism of the state representation the precision of the model
could clearly be improved by choosing more complex algebraic structures but which remain
interpretable, and on the other hand to show all the richness of the state representation in terms of
functionalities which could be directly usable by a coach or a physical trainer. So before burying the
FFM model for pure machine learning techniques, this study proposes to take a good look at all the
richness of this type of model. It goes without saying that our study would require physiological
validation before it could be considered in practice, but that is not our purpose here, we simply want
to encourage sports trainers to ask themselves training questions from a control theory perspective.

The outline of this paper is as follows. Section 2 reviews the mathematical foundations of Banister's
model, makes explicit the state representation in continuous and discretised time. Section 3 explains
the least squares algorithm for the identification of linear dynamic models like Banister's. Section 4 is
dedicated to the control based on a state representation, it opens new perspectives for the
determination of the most appropriate training for an athlete's state. Section 5 presents the concept
of an observer that allows the FFM model to correct its predictions from observations or to no longer
make assumptions about the initial values of fatigue and fitness. Section 6 introduces the concept of
diagnosability of dynamical systems: this concept could help to prevent injury risks. Section 7 describes
how the Kalman filter can be combined with a state-space representation of a FFM to obtain better
estimates of fitness and fatigue with uncertain incoming data. A conclusion looks at the new
perspectives that the FFM could offer in terms of functionalities to coaches and trainers.

    2. State representation
There are several advantages to using the state representation formalism and the related transfer
functions as a model for the relationships between the training loads and the fitness or fatigue
variables exploited in FFM related papers.
Firstly, Banister's original model corresponds to the difference of two simple first order transfer
functions (equation 1), but it could be extended to more complex transfer functions to better match
performance observations. This would allow much more sophisticated dynamic relationships between
loads and state variables to be modelled. The idea of this section is to provide an understanding of the
origin of the equations proposed by Banister so that they can be easily extended to more sophisticated
models. The only drawback of this state representation-based extension would be the loss of direct
physiological interpretation, but the model identification phase would not be more complicated.
Furthermore, load and performance are two real signals that could be extended to input and output
vectors (several types of training loads could be defined and various performance measures could be
collected) if one wished to have a multidimensional view of both load and performance. This extension
to the multidimensional case of load and performance presents no difficulty in the state representation
framework.
Secondly, transfer functions are the basic tools of control theory. Optimal control theory is a branch of
mathematical optimisation that consists of finding a control for a dynamic system over a period of time
such that an objective function is optimised. In classical linear quadratic (LQ) optimal control problems,
the resulting control law (i.e. the training loads in our case) can be provided analytically from the
algebraic structure of the dynamic system and the expected output. The optimal control law is a time-
varying linear function of the state variables. The control theory framework thus offers the possibility
to design the optimal training loads to be planned in order to reach a given performance set point
while minimising some energy criteria that can be considered as a weighted function on state variables
(e.g. fitness, fatigue, etc.) and inputs (e.g. training load doses) in LQ problems. This is a trade-off
between energy cost and response time of the closed-loop system, and depends on the vision of the
decision maker (e.g. the fitness trainer's strategy). However, although the first FFM models appeared
almost 50 years ago, their use to design optimal training load planning is systematically considered
through simulations to our knowledge, whereas their main advantage lies in their algebraic structure
for control purposes which avoids the combinatory of simulations!
Finally, let us add that the untapped algebraic structure of FFM models would also provide state
observers of fitness and fatigue. A state observer is a system that provides an estimate of the internal
state of a given real system, based on measurements of the input and output of the real system. In our
field of study, it could be used to accurately estimate the state variables of athletes (fitness and fatigue)
or to readjust the model through performance observations. One could have a systematic estimation
of the state of fatigue and compare it for example to the subjective Rating of Perceived Exertion (RPE
- level or index of perceived effort). The algebraic structure of a FFM model also allows the generation

of analytical redundancy relationships between measured quantities which are indicators of anomalies
in the athlete's behaviour, which could be used to prevent a risk of injury or counter-performance.
Lastly, the modelling of measurement or model uncertainties is done naturally by adding noise to the
state and observation equations.
This section therefore introduces the state representation, which constitutes the formal framework of
Banister's model; from this theoretical framework, the different control or diagnosis functionalities
useful to the physical trainer or the sports coach will be developed in the following sections. The
following sections address these issues with the state representation formalism, which we believe
should have been introduced in the early stages of the FFM model to avoid confusion and limit the
almost hieratic proliferation of Banister model extensions.

     2.1.       Continuous time modelling
A dynamic model of a continuous system can be written as:

dX (t )
        = f ( X ( t ) ,U ( t ) )                                                                                   (2)
 dt
Y (t ) = v ( X ( t ) , U ( t ) )                                                                                   (3)

where U ( t ) is the input to the system and Y ( t ) the output, i.e. the quantities of interest for the study
and X ( t ) the vector of state variables. The output values are measured while the input values may be
adjusted to vary the output. State variables are generally not measured for reasons of infeasibility or
cost. A single-variable system has only one input signal and one output signal.
If the dynamic model is linear and time invariant equations (2) and (3) become:

dX
   = AX ( t ) + BU ( t )                                                                                           (4)
dt
Y (t ) = CX ( t ) + DU ( t )                                                                                       (5)

U ( t ) , Y ( t ) and X ( t ) are vectors in the general case.

Equation (4) is called the state equation and is the differential equation that defines the dynamic
behavior of the system. Equation (5) is called the observation equation. C is the observation matrix.
In general, it is difficult or expensive to measure all the state variables. The use of the model to make
predictions at a given time horizon is therefore based on the state equation.
If the system is single-variable, linear and time invariant (which is the case with the Banister model),
then the input output differential equation can be written as:

d n y (t )         d n−1 y (t )        d n−2 y (t )                                  du (t )           d mu (t )
           + an −1              + an−2              + .. + a0 y (t ) = b0u (t ) + b1         + .. + bm
                                                                                                                   (6)
  dt n               dt n−1              dt n−2                                       dt                 dt m
with m  n
A possible state representation for the system described by (6) is:

                                                                                     
                X (t )                                                   X (t ) 
                                
                                                              .. 0 
                                                                                          
                                    0   1   0                                               0
                dX                                                     dX
                                                                                        
                       dt   0         0   1                 .. 0            dt  0 
dX (t ) d  2                                                                         
         =  d X 2 = 0                0   0                 .. 0   d 2 X 2  + 0  U ( t )
   dt       dt         dt                                                     dt                         (7)
                                  ..  ..  ..             ..    ..                       ..
                   ..                                                    ..           
                n −1            
                                 −a0 −a1 −a2                       
                                                           .. −an −1   n −1             
                                                                                         1 
                dX                                                    dX             
                      dt n −1                                                dt n −1 
Y (t ) = b0 b1 .. bm 0 ... 0 X (t )

The Laplace transform can be introduced to compute the ratio Y ( p) / U ( p) that is defined for single
input-single output system as the transfer function H ( p ) between the output and the input of the
system with null initial conditions. Equation (6) becomes:

p n y( p) + an−1 p n−1 y( p) + an−2 p n−2 y( p) + .. + a0 y(t ) = b0u (t ) + b1 pu ( p) + .. + bm p mu ( p)


and: H ( p ) =
               Y ( p)
                      =
                               ( b0 + b1 p + .. + bm p m )
                                                                                                              (8)
               U ( p ) ( a0 + .. + an −2 p n −2 + an −1 p n −1 + p n )

Example 2: Let's go back to the Banister model with the state representation. The original Banister
model will be used in each section to illustrate the concept introduced by the section.

The basic equations are: assuming kh  kg  0 and  g   h  0

 dg (t )           1                     1         
 dt =  (t ) −  .g (t )                 −
                                             g
                                                 0 
                              g(t )                g (t )  + 1  (t ) = A  g (t )  + B (t )
                               =
                     g
                                                                                                       (9)
 dh(t ) =  (t ) − 1 .h(t )   h(t )   0       1   h(t )  
                                                − 
                                                                     1             h(t ) 
 dt                                    
                   h                             h 
                                         
                                                                     B

                                                       A


g (t ) and h(t ) are the state variables of the system.

                                            g (t ) 
P = kg .g (t ) − kh .h(t ) = ( k g   −kh )          = Cx(t ) with C = ( k g    −kh )                        (10)
                                            h(t ) 
In Laplace transform, with null initial conditions (i.e. for variations around an equilibrium point), we
can write:

                                                                           1
                                                             g ( p) =             ( p)
 dg (t )           1                            1                            1 
                                                            
 dt =  (t ) −  .g (t )  pg ( p) =  ( p) −  .g ( p)               p + 
                                                                              g 
                    g                            g                   
                                                                                                         (11)
 dh(t ) =  (t ) − 1 .h(t )   ph( p) =  ( p) − 1 .h( p)   h( p ) =      1
                                                                                    ( p)
 dt              h                          h                         1
                                                                       p+ 
                                                                           h 

                          g (t ) 
We have the state                 as a function of the input and if we multiply the state by C = ( k g      −kh ) ,
                          h(t ) 
we obtain the output as a function of the input using the Laplace transform.
And as a result:

                              
                              
           kg          kh     
P( p ) =           −            ( p)
                             
                                                                                                                (12)
               1        1
           p+   p+ 
              g     h  
                             

                                 −t           − 
                                                  t               −
                                                                     t
                                                                                   −
                                                                                      t

 P (t ) = P (t ) − P* =  ()  g
                            t *  k e g
                                        − k h e  h
                                                    
                                                    
                                                      =  (t )* e
                                                                    g
                                                                       −  (t )* e   h
                                                                                        = g (t ) − h (t ) 1
                                                   
This is the equation of the original Banister’s model (equation 1).
These equations allow prediction or simulation to calculate the state variables and then, if necessary,
the outputs of the system with the observation equation.

When  (t ) is an impulse (what Banister calls doses seen as diracs),  (t ) =  ( t ) , i.e  ( 0 ) = 1
if t = 0, 0 else , then  ( p ) = 1 and we check the boundary conditions at t = 0 and t →  :

lim pP( p) = lim P(t ) = (k g − kh ) and lim pP( p) = lim P(t ) = 0                                         (13)
p→                   t →0                                          p→0            t →


       2.2.      Discrete time modelling
This view of continuous time allows us to find the equivalent of Banister's convolution products in
Laplace very easily, but it is sometimes not easy to implement numerically, so we prefer to discretise
time, i.e. time only takes discrete values t = kT or t = k when the sampling period T = 1 (which will
be the case in the simulations of this study (T = 1 day ) as assumed in Banister's model, without losing
generality).

       2.2.1. The input is seen as a train of pulses
This is the basic assumption of Banister's model: the training load is a train of training pulses or "doses".
Example 3: The discretization of the above convolution product can be done directly. If the sampling
                                        t      t         ( t −u )
                                    −                −
                                        g                g
period T is 1, g (t ) =  (t )* e            = e                    (u)du is written as:
                                              u =0




1
    * is the convolution product.

           n             −
                             ( n−i )      n           −
                                                          ( n−1−i +1)        −
                                                                               1
                                                                                    n−1        −
                                                                                                  ( n−1−i )             −
                                                                                                                           1

g (n) =   (i ).e                     =   (i ).e                                   (i ).e
                              g                             g               g                     g                   g
                                                                        =e                                   +  (n) = e .g (n − 1) +  (n)
          i =0                           i =0                                       i =0                   
                                                                                                           

                                                                                                                                           (14)2
The formulation of the Banister model in the form of a recurrence equation can be useful in simulation
or prediction in particular.
For the record, the discrete time representation is less abstract because if the input is a train of pulses,
one way to interpret the convolution product is to sum the impulse responses to each of the pulses.
The responses are all the same within one multiplier and one delay.
                                                                                       Impulse response h(t)
                    w


                                                                                     W(0) x          h(t)
                    0



                                                                                     W(T) x                 h(t-T)
                                   T


                                                                                    W(kT) x                               h(t-kT)
                                                 kT




                    Fig. 2. Interpretation of the response to a pulse train by a linear system
                                                                                               n
Thus, y ( t ) =     (iT ).h(t − iT ) and if T = 1: y ( n ) =  (i ) .h(n − i) . This illustration allows us to
                     i
                                                                                              i =0
interpret the concept of the convolution product used in the FFM model and to see that this principle
is transposable to any transfer function.

     2.2.2. With the z-transform
When working in discrete time, another way of proceeding is to use the z-transform and not the
Laplace transform. The z-transform of a unit pulse is 1 and we have the table of transforms which gives
us:
                                          Temporal signal Laplace transform z-transform

                                                e− at                                 1                           z
                                                                                     p+a                      z − e− aT



2
   This equation is the mathematical discretization of the convolution product as conventionally done in signal processing. It
is not quite the recurrence equation often found in the sports literature. It is, however, the theoretical calculation associated
with this model and we re-demonstrate it below using the z-transform. We will see in the next section that by modelling the
load no longer as a train of pulses, but as a constant piecewise signal, we find a more interpretable temporal causality.

Example 4: Thus for the fitness function of the Banister model for example g ( p) = F ( p). ( p)
 g ( z ) = f ( z ). ( z ) , we calculate:

                              
                              
                       1                  z
TZ ( g ( p ) ) = TZ             (z) =            (z)
                         1                  −
                                                 1
                     p+              z −e g
                                                
                          
                         g 


This gives the recurrence equation in discrete time:
                     1                                             1
                 −                                            −
g ( n + 1) − e            g (n) =  ( n + 1) or g ( n ) = e            g (n − 1) +  ( n )
                     g                                           g



The recurrence equation (14) obtained by the direct discretization of continuous time in the example 3
can be easily found with z-transform.

    2.3.     The input seen as a continuous signal

Another load model hypothesis would be to see the input not as a pulse train, but as an input variable
with a constant value over a period between two drives. The load is then more realistically modelled
as a sequence of slots (a piecewise continuous signal) and no longer as a pulse train. It is not very
realistic to imagine that an athlete could take a dirac as a load, as proposed in the original Banister
model. In this section, we propose some reminders to transform the input signal into a piecewise
continuous signal.

For the record, let's consider an elementary slot of duration 1 (sampling period T=1) and its z-
transform:

             U(t)
                 Bo                                    Blocker                        Bo
                                                         B0
                      0                                                                             T
                                                                                        0
                                                                                      -Bo

                                                 Fig. 3: From impulse to slots
The slot is seen as the sum of two steps (the first one starts at 0 (blue) and the delayed one (red) is of
negative sign). Hence, the Laplace transform is:

                 1 e−Tp 1
TL ( B0 ( t ) ) = −    = (1 − e−Tp )
                 p  p   p
Now, let's imagine that the load is a sequence of slots, i.e. we block the values of the pulse train over
a sample period:

                             U

                                                                                             Y(p)       Y(i)
                                                    B0(p                      H(p))

We then have:

                                                     H ( p)         H ( p)        −Tp H ( p ) 
G ( z ) = TZ ( B0 ( p ) H ( p ) ) = TZ  (1 − e −Tp )         = TZ           − TZ  e           
                                                       p            p                   p 
                                                                                                             (15)
                             H ( p )  −1  H ( p )                         H ( p) 
                                                             = (1 − z ) TZ 
                                                                       −1
                      = TZ            − z TZ                                        
                             p                    p                       p 

Finally, equivalently to (8), G ( z ) can be written as the ratio of two z-polynomials:

           N ( z)
G ( z) =          (z-transfer function)                                                                      (16)
           D( z )
Example 5: Thus, for the Banister model we have:

                                 
                                 
              kg          kh     
P( p ) = 
                    
                       −
                                  ( p) and the table of transforms gives :
           p+ 1   p+    1
                g      h  
            
          
                                  
                            H ( p)


                              Temporal signal Laplace transform            z-transform

                                (1 − e ) .u(t )
                                     − at                   a                (1 − e ) z
                                                                                  − aT

                                                       p ( p + a)
                                                                         ( z − 1) ( z − e )
                                                                                         − aT




                                                                                                         
                                                                                                         
                                            kg         kh                          kg            kh      
TZ ( B0 ( p ) H ( p ) ) = TZ  B0 ( p )                           = (1 − z ) TZ 
                                                                            −1
                                                      −                                          −
                                                                                                     
                                         p + 1   p + 1                     p p + 1  p p + 1  
                                              g     h                          g        h  
                                                                                                       

                                                     −
                                                        T
                                                        g
                                                                       −
                                                                           T
                                                                              
                                                1 − e            1 − e 
                                                                           h

P ( z )                                                                   
         = (1 − z −1 ) TZ ( H ( p ) ) =  g k g            − k                                          (17)
 (z)                                                −
                                                        
                                                         T
                                                           
                                                               h h
                                                                        −
                                                                           
                                                                            T
                                                                              
                                                z −e g           z −e h 
                                                                           
                                                                           

               −
                   T
                                              −
                                                 T
                                                                         −
                                                                            T
                                                                                                 −
                                                                                                    T
                                                                                                       
 g ( n) = e            g ( n − 1) +  g 1 − e   ( n − 1) , h ( n ) = e h ( n − 1) +  h 1 − e   ( n − 1)
                   g                            g                         h                      h
                                                                                                    
                                                                                                    
Note that these recurrence equations are obviously different from those of the Banister model
established earlier. The z-transform is the most convenient tool to establish these recurrence equations
which give the dynamics of a system.

Another way of proceeding for discretisation with a continuous input is to discretise the differential
equation directly over a sample period:

dX (t )
        = AX ( t ) + BU (t )
 dt
The solution of the homogeneous differential equation without second member BU (t ) is:
X H = Ce A(t −t0 )

To calculate the global solution, the method of variation of the constant is used:
                                                                                      t
C ' e A(t −t0 ) = BU (t )  C ' = e − A(t −t0 ) BU (t )  C =  e − A ( −t0 ) BU ( )d + c
                                                                                      t0


                                               t                                                                      t
X (t ) = e ( 0 ) X ( t0 ) + e A(t −t0 )  e− A( −t0 ) BU ( )d = e (                                  X ( t0 ) +  e (
           A t −t                                                                          A t − t0 )                      A t − )
                                                                                                                                      BU ( )d
                                t0                                                                           t0
              c = X ( t0 )


If we discretise between two consecutive instants between which the input has remained constant
(blocker principle) we obtain a recurrence equation which is none other than the discrete equation of
state:

X ( ( k + 1) T ) = e AT X (kT ) + ( e Bd )U  kT
                                                   ( k +1)T   A( ( k +1)T − )
                                                                                            k


                    = e X (kT ) − (  e Bd )U = eX (kT ) + (  e Bd )U
                                               0                                                             T
                             AT                       A                         AT                              A
                                               T                        k                                   0                         k
                                                                    A
                                                                                                                  B

Or:
The continuous model :

                                                                                                                 ( pI − A) X ( p ) = BU ( p )

       ⎯⎯⎯⎯⎯→
               X = AX + BU
               Y = CX + DU                                                                                       
                                                                                                           ⎯⎯⎯⎯⎯⎯⎯⎯
                                                                                                                   →
                                                                                                                            (                     )
                                                                                                                  Y ( p ) = C ( pI − A)−1 B + D U ( p )

           State representation                                                                                             transfer function
                                                              null initial conditions


Becomes discreet:

                                                                                                                 ( zI − A ) X ( z ) = BU ( z )
                                                                                                                 
              X k +1 = AX k + BU k
             Y =CX + DU                                                    
                                                                                                                 
                                                                                                            ⎯⎯⎯⎯⎯⎯⎯⎯
                                                                                                                    →
                                                                                                                            (            −1
                                                                                                                                                  )
                                                                                                                 Y ( z ) = C ( zI − A ) B + D U ( z )
       ⎯⎯⎯⎯⎯→
              k        k
            State representation
                                k
                                                                                                                           Transfer function
                                                               null initial conditions




Exemple 6: This formula is applied to the Banister fitness function (or fatigue function):
                                                                 T
                         −
                              1
                                T                  −1                     1
                                                                            − T                −T   
g ( ( k + 1) T ) = e                                       .1. ( kT ) = e     g (kT ) −  g e g − 1  ( kT )
                             g                                              g
                                    g (kT ) −  g e  g


                                                         0                                      
                       −
                            1
                              T                      − 
                                                       T

                                  g (kT ) +  g 1 − e   ( kT )
                           g                          g
                 =e
                                                        

or for T = 1 :

             −
                  1
                    T                        − 
                                               T                          1
                                                                        − T                   − 
                                                                                                T

g ( n) = e              g (n − 1) +  g 1 − e   (n − 1) , h ( n ) = e g (n − 1) +  h 1 − e   (n − 1)
                 g                            g                        h                     h

                                                                                             

The same formulae are found as in the z-transform in the example 5. The z-transform allows us to
obtain these relations more directly without doing integral calculations. These recurrence equations
are used for prediction or simulation to calculate the state variables, and then if necessary the outputs
of the system.
Example 7: The parameters we have chosen for this fitness-fatigue model simulations are commonly
found in the literature:

                                                h        g        kg       kh

                                             10 days 30 days 0.030 0.035


The quantitative values of these parameters are not essential to this study, we simply wanted to take
orders of magnitude that make sense for purely illustrative purposes of what can be achieved in control
on this type of system. The following simulations were carried out in Matlab. The "athlete" system in
open loop is then described by the following diagram:




                         Fig. 4: The 'athlete' system in open loop in Matlab/Simulink environment


The initial conditions of the system are usually set at g (0) = h(0) = 0 if the athlete has not exercised
for a significant period of time, otherwise these initial values may have to be estimated a priori (see the
section with an observer). Similarly, it is generally assumed that P (0) = 0. Null initial conditions refer
also to variation studies around equilibrium points.

Under these conditions, the response to a pulse from the load w(t ) at t = 0 is as follows:

                                                  Time in days
                                                          perf




                                     Fig. 5: 100-day impulse response

It can be noted that after 100 days, the steady state is still not reached.

If now the input w(t ) is a pulse train of a 20-day period, i.e. there is a training session every 20 days:




                                                 Time in days
                                                         perf




                                 Fig. 6: Response to a 20-day pulse train

With a 10-day pulse train (1 training session every 10 days):




                                                 Time in days
                                                         perf




                                 Fig. 7: Response to a 10-day pulse train

With a pulse train of period 1 day (training every day):




                            Fig. 8: Response to a pulse train of period 1 day

The time constants of the system mean that when the frequency of training is daily, the jerks in response
disappear completely.

Finally, let's look at the indicial response of the system, i.e. the response to a unit step ( w(t ) = 1
 if t  0 ,0 otherwise ):




                                                 Time in days
                                                         perf




                                     Fig. 9: 100-day index response

There is no difference between the indicial response and the response to a pulse train corresponding to
a daily training with the time constants of the fitness-fatigue model. For daily training, we can see w(t )
as a continuous signal whose amplitude can even be varied over the course of the day (alternating rest
and effort times over the same day). Seeing w(t ) as a continuous signal seems to us to be a more
realistic representation than reducing training to a pulse.

We wanted to show by these calculations the genesis of the recurrence equations and convolution
products that are used in the Banister model. The reader is thus given all the tools to imagine more
complex models instead of the Banister model. This section aims to demystify the equations used in
FFM models. We wanted to make explicit the mathematical formalisms that allow us to understand
the convolution products used in FFM models. We have dedicated a point to the continuous/discrete

duality of the representation of the load in the input of the FFM model: the idea is to show that when
we will be able one day, thanks to the Internet of Things (IoT) for example, to observe the load as a
continuous signal in quasi real time, the extension of the FFM model will be quite natural. Having
explained the mathematical genesis of the FFM model through the state representation, it is also clear
that any extension of Banister's original model to any continuous linear invariant system (CLI) is not a
problem. We have recalled that the state formalism is very general and that it applies to any CLI system,
whatever the number of inputs/outputs, whatever the order of the differential equations linking inputs
and outputs, whatever the initial conditions, and that this formalism is reduced to two very simple
equations: a first-order differential equation (admittedly matrix) and a linear output equation.

       3. Identification of a linear dynamic model
We will now use the definition of the z-transform to identify the performance dynamical model.
We have just seen that for a linear model of a discretized dynamical system, we have:

                               N ( z)
y ( z) = H ( z)u ( z) =               u ( z ) (see equation(16)) where N ( z ) and D ( z ) are polynomials in z
                               D( z)
or :

        b z −1 + b2 z −2 + b3 z −3 + .. + bm z − m
y ( z) = 1                                         u ( z)                                                                          (18)
           1 + a1 z −1 + a2 z −2 + .. + an z − n
This gives the recurrence equation in discrete time:

y ( k + 1) + a1 y ( k ) + a2 y ( k − 1) + .. + an y ( k − n + 1)
                                                      = b1u ( k ) + b2u ( k − 1) + b3u ( k − 2 ) + .. + bmu ( k − m + 1)

       y ( k + 1) = −a1 y ( k ) − a2 y ( k − 1) − .. − an y ( k − n + 1)
Or:
                                                      + b1u ( k ) + b2u ( k − 1) + b3u ( k − 2 ) + .. + bmu ( k − m + 1)
The equation is available at k − n + 1  0 or: k  n − 1                                                                           (19)
Let's imagine that we collect N measurements, then we establish the following system of equations:

                                                                                                                     ⎯⎯⎯
                                                                                                                       :( n + m )1
                                                                                                                                    →
                 ⎯⎯→
                  Y : N +11
                                                                ⎯⎯⎯⎯
                                                                 H :( N +1)( n + m )
                                                                                      →
                                                                                                                          a1 
  k = n − 1  y ( n)           − y ( n − 1)       − y ( n − 2) ... − y (0) u ( n − 1) ... u ( n − 1 − m + 1)           ... 
    k=n      y (n + 1)              − y (n)       − y ( n − 1) ... − y (1)      u (n)     ... u ( n − m + 1)
                                                                                                                         
                           =                                                                                          an 
                                      ...              ...     ... ...            ...     ...        ...              
                                                                                                                      b1 
                                      ...              ...     ... ...            ...     ...        ...              ... 
k = n + N − 1 y ( n + N )   − y (n + N − 1) − y (n + N − 2)... − y ( N ) u (n + N − 1) ... u ( n + N − m)         
                                                                                                                          bm 
which we note: Y = H where  is the vector of system parameters.
The measurements of u and y (they appear in Y and H ) are used to calculate the parameter vector
 .  is chosen to minimize the model error: Y − H  .

                                                                                               1
The least squares criterion to be minimized is therefore defined: J ( ) =                       ( Y − H ) (Y − H )
                                                                                                           T

                                                                                               2
Or by using the properties of the transpose:

                                       (
2 J ( ) = (Y − H ) (Y − H ) = Y T − ( H )
                        T                          T
                                                       ) (Y − H )
          = Y T Y − Y T H − ( H ) Y + ( H ) H = Y T Y − Y T H  −  T H T Y + ( H ) H
                                   T           T                                     T



The derivative with respect to  is calculated to find the minimum of J :

    J ( )
2             = 0 − H T Y − H T Y + 2 H T H
     

J ( )
          = 0  H T H = H T Y   = ( H T H ) H T Y
                                                   −1
                                                                                                   (20)
    
This is the analytical least squares solution.
The training of the dynamic model linking input and state is reduced to a least squares estimator and
therefore requires a very reasonable amount of training data. In the case of the Banister model, there
are only four parameters to identify (Busso et al., 1997).
This algorithm allows very little data to be used to identify the FFM model. In any case, the amount of
data required for parametric identification of the FFM model is nothing like the amount of data
required for a machine learning approach, i.e. without assumptions about the relationships between
inputs and outputs.
We have seen the abstraction that state representation allows and the efficiency of the associated
mathematical tools, the ease of the identification stage of such models. We will now see the
functionalities that state representation and linear automatics offer and that could be as many
transcriptions of crucial questions in sports training sciences.

      4. Control
A first question that the Baslister model could at least partially answer is the definition of the optimal
training load: what input loads should be applied to optimise performance over a given range. In
process control theory, this question is related to the control of dynamical systems. We can try to
control a system by minimizing an energy criterion (here the fatigue of the athlete for example) or by
imposing a forced dynamics of the system in closed loop. These are the two points of view that we will
deal with in this section.

      4.1.          Optimal control
                                                                           dX (t )
                                                                                    = AX ( t ) + BU (t )
The initial system is represented by the state and observation equations:  dt
                                                                          Y (t ) = CX (t )

The optimal state feedback control of this system is described by the equations below. The idea is to
adapt the input signal according to the state of the system. The input U (t ) becomes the control input
of the system. A control law is implemented which is the resultant of a feedback from the state and a
                c
set point Y (t ) , which is fixed a priori (we will take a unitary step in the simulations without losing
generality):

U (t ) = − FX (t ) + GY c (t )
The equations of the looped system then become:

 dX (t )
          = ( A − BF ) X ( t ) + BGY c (t )
 dt                                                                                                     (21)
Y (t ) = CX (t )

G is chosen so that Y = Y in the static regime.
                                c


The diagram below summarises this modelling:


                           Yc                     U                            X       Y
                                    G        +              B        +     ∫       C

                                                          Athlete system   A
                                                                    -F

Fig. 10: Yc the input of the system (the desired performance), U the control law (the load W) ,Y the output (the
                          real performance) and X the state ([g; h] in the Banister model)

The optimal quadratic control consists in searching for the matrix F , which will minimize the following
energy criterion J :
      +
 J =  [ X t (t )QX (t ) + U t (t ) RU (t )]dt
      0

Q  0, R  0
The optimal state feedback control is given by the formula:

U (t ) = − FX (t ) with F = ( R + BT PB ) BT PA
                                                 −1
                                                                                                         (22)

where P is the solution of the Ricatti equation:

              (
P = Q + AT P − PB ( R + BT PB ) BT P A
                                        −1
                                                      )                                                  (23)

Details of the calculations that lead to this result are provided in Annex 1 of this document.
Example 8: Let us illustrate the principle of optimal quadratic control with given values for Q and R in
the framework of the Banister model. The larger the scalar R, the more important it is to take into
account the load imposed on the athlete in the training strategy. The Q matrix can be seen as a
weighting matrix in the simplest case where the Q matrix is diagonal. Thus, if Q is diagonal, the smaller
Q11 is compared to Q22 , the more attention will be paid to not tiring the athlete in the training strategy;
conversely, the smaller Q22 is compared to Q11,, the more priority will be given to the dimension of
fitness rather than that of fatigue during training (the athlete will not be hesitated to be tired).

The closed loop diagram is the following:

                                     Fig. 11: The closed-loop athlete system

Below is illustrated response to a unitary setpoint step filtered by a reference model (e.g., a simple 2
order system) to make the setpoint signal Pref smoother.

                                                                            1 0 
                    Quadratic control, indicial response R = 10 and Q =            
                                                                             0 100 




Fig. 12: With these values of R and Q, the importance given to the load, R, is consequent, and the
weight given to fatigue (Q22 ) is very great compared to the weight given to fitness (Q11 ). In other words,
choosing these parameters R and Q corresponds to a training strategy where the main thing is not to
tire the athlete. After 70 days of training, however, the performance has still not reached its desired
static value of 1! These values could of course be refined, in particular by decreasing R, in order to have
a faster response, but the aim here was simply to illustrate a training strategy whose objective is to
save and protect the athlete.
In conclusion, when we have a linear dynamic model of the system, we can analytically define the state
feedback F to be applied and then define analytically the control law that will minimise a given energy
criterion. Optimal control replaces in this case a reinforcement learning algorithm that would require
a substantial learning base to identify the optimal load to apply according to the state of the athlete.

    4.2.     Control by state feedback and pole placement
As before, a control law is implemented which is the result of a feedback from the state and a setpoint
Y c (t ) (the drive load) which is fixed a priori: U (t ) = − FX (t ) + GY c (t ) . The equations of the closed-
                                                          dX (t )
                                                                   = ( A − BF ) X ( t ) + BGY c (t )
loop system are therefore as in the previous subsection:  dt
                                                         Y (t ) = CX (t )

and G is chosen so that Y = Y in static regime ( G = pinv(C ( BF − A) B) ).
                                 c                                             −1



The difference with the approach known as optimal quadratic control lies in the strategy of choosing
 F : the state feedback is no longer chosen in order to minimize this or that energy criterion as
previously, but in order to choose the dynamics of the looped system. The dynamics of the closed loop
system is ( A − BF , BG, C ) where ( A, B, C ) is the dynamics of the initial system . In order to choose
the dynamics of the looped system, we are therefore interested in the poles or eigenvalues of A − BF
. These eigenvalues must already be chosen so that the looped system is asymptotically stable
(negative real parts). Eigenvalues should also be chosen that are pure reals in order to avoid
oscillations. For a system of dimension n , we therefore have n poles to be fixed  p1 , p2 ,.., pn  which
                                            1                           1
are chosen for instance such as p1 = −          and pi , i  1, pi         so that the looped system has a
                                           d                           d
dominant transient response which corresponds to the response of a first order time constant  d since
the time constants corresponding to the other poles are negligible compared to  (quasi-
instantaneous response on the scale of  d ). This is called state feedback control by choosing the poles
of the closed loop system.

Example 9: The idea is to a priori choose the eigenvalues 1 and 2 of A − BF in the 2-dimensional
Banister’s model and then compute the feedback control F that provides the expected dynamics of the
closed loop system. This makes it possible to control the date by which a performance must be achieved.

          1                                    1          
          −         0                         −      0 
A − BF =                 − 1 ( f     f2 ) =              −  f1    f2 
                                                                             with F = ( f1    f2 )
              g                                      g

                              1                               
                       1  1                            1   f1      f2 
          0         −                          0      − 
                     h                                h 

          1               
          −  − f1   − f2 
A − BF =                  
              g

                    1     
          − f1     − − f2 
                    h    
The eigenvalues 1 and 2 of A − BF are such that:

                  1      1      
Tr ( A − BF ) = −  + f1 + + f 2  = 1 + 2
                        h     
                   g            

                 1      1      
det ( A − BF ) =  + f1   + f 2  − f1 f 2 = 12
                       
                  g     h      
This leads to:

                 1 1                             1 1          
       12 +       + 1 + 2   g h  12 +  + 1 + 2  
                g g          =                g g         
f1 =                                                                                             (24)
                1 1
                 − 
                                                  ( g −  h )
                 h g 

                                                    1 1             
                                       g h  12 +    + 1 + 2  
                                                   g g
                    1        1                                       
f 2 = −1 − 2 −         −        −                                                              (25)
                    g       h                    ( g −  h )
The state feedback matrix F is calculated by choosing the eigenvalues 1 , 2  0 (asymptotically
stable system) and 1  2 (dominant transient response) in order to obtain the desired dynamics
for the looped system.

Example 10: The simulation is processed with  d = 6 days as the closed-loop time constant, and the
setpoint is simply modified with a second-order reference model (same filter as in example 8). This
experimentation makes it possible to have a "softer" signal at the input in order to avoid too violent
initial load increases (horizontal tangent at the origin).




                         Fig. 13: Response with a pole placement approach  d = 6 days

The reference model makes the effort rise slower. The change in set point is smoothed by the reference
model. This closed-loop system appears particularly relevant since it has a very interesting response
time while limiting the amplitude of the initial load. Contrary to the study of open-loop loading, where
only the amplitude of the load was controlled without any guarantee of the response time, this time
the dynamics of the performance are controlled while being able to define a template to follow. In

practice, this model makes it possible to determine the control law w(t ) which takes into account the
                                                     g (t ) 
state of the athlete (i.e. w(t ) = G Pr ef ( t ) − K         ), i.e. the effective load to be applied to the
                                                     h(t ) 
athlete, in order to follow the expected performance.

    5. The observer
In general, the state of a system is not completely observed (due to a lack of sensors for technical or
financial reasons), and an estimator is sought. This estimator corresponds to the diagram of an
observer K as shown in Figure 14. The aim is to obtain an estimate of the state, i.e. the fitness
variables g and the fatigue variables h in the Banister model, while only the output P is measured.
Remember that most studies in the literature assume that the state variables are zero at t = 0 . It is
because only variations around an equilibrium phase are studied where state variables are fixed but
not null (except after a long rest period).
Example 11: Thus, the problems of imputing the load perceived by the athlete during a training session
could be brought closer to the construction of a state observer. The estimator could be used to estimate
fatigue and fitness when the Rating of Perceived Exertion (RPE) is not available at each training session.
An interesting manipulation could also be to compare the state estimated by the observer with the data
from the RPE assessment: if the estimator proves reliable then the "RPE" could be systematically
calculated after each training session. If the fitness variables g and fatigue variables h can be simulated
with the previous equations, the observer allows the model to be "recalibrated" with the available
observations, in this case the performance, for a more precise estimation of the state variables or the
detection of disturbances. In particular, it allows the initial values of the state variables to be
eliminated.
The result we are interested in is the following:

                                    U                              X        Y
                                          B         +          ∫       C

                                         Athlete system        A

                                               + - ~Y          C
                                   Y
                                                                       X~
                                                           +       ∫
                                   U
                                           B
                                                Observer           A

                                        Fig. 14: The observer scheme
Let us detail the calculations in the framework of discrete modelling. In the discretized representation,
we have seen that the state equations of the system are:

          X k +1 = AX k + BU k
System:                         and for the observer of Fig. 14:
          Yk = CX k

              
                                                (        )
           X k +1 = AX k + BU k + K Yk − Yk = AX k + BU k + KC X k − X k
Observer:  
                                                                                         (   (26)
                                                                                                  )
           Yk = CX k
             
KC ( X k − X k ) = K (Yk − Yk ) is the innovation factor, it allows the model to be adjusted to the
observations. The drift of the model is thus controlled. Now let us introduce the estimation error
           
Ek = X k − X k and establish the recurrence equation it verifies.
 
                               (          )
X k +1 = AX k + BU k + K Yk − Yk = AX k + BU k + KC X k − X k          (             )

Yk = CX k                                                                                                (27)
                   
                                   (             )       (
 Ek +1 = X k +1 − X k +1 = A X k − X k − KC X k − X k = ( A − KC ) Ek)
This gives the estimate :
                                                                                            U 
X k +1 = ( A − KC ) X k + BU k + KCX k = ( A − KC ) X k + BU k + KYk = ( A − KC ) X k + ( B K )  k 
                                                                                                 Yk 
                                                                                                         (28)
Note that if we are interested in the asymptotic stability in this discrete representation, the
eigenvalues of A − KC must be of modulus strictly less than 1 (reason for a convergent geometric
sequence). The calculations below illustrate how an estimate of the state is obtained from the
measured output P and the input .
Example 12: Let us construct an observer for the Banister model, and take the continuous time model
                                                                                                       g(t ) 
to illustrate the two perfectly equivalent views. The state equation for the observer X = 
                                                                                                          
                                                                                                                 ,
                                                                                                       h(t ) 
where the state estimate is corrected using the output measurement, is:

 g
   (t )      g
                  (t )                               g (t )  
         = A         + B (t ) + K  P ( t ) − C.          
 h
              h
                  (t )                                 h (t )
   (t )                                                  
                               1                                        
                                 −             0 
             (t ) − g(t )     g
          g                                                               ( g − g) (t ) 
                          =                     −  K1  ( k      kh )                  
                                                        g
          h         
          (t ) − h (t )    0                1   K2 
                                              − 
                                                                              (
                                                                            
                                                                                         )
                                                                             h − h (t ) 
                                                                                              
                                              h 
                                                                          

By introducing the differential equation of the estimation error:
          1                                           1                       
         −        0                                   + K1k g        K1kh   
E(t ) =  
                g        −  K1  ( k   kh ) E (t ) = − 
                                                           g                       E (t )
                            g            
                      1   K2                                       1           
           0     −                                  K2kg           + K 2 kh 
                   h                                             h          

                                            1                          
                                              + K1k g        K1kh     
E(t ) = ( A − KC ) E ( t ) with A − KC = −                            
                                               g
                                                                                                    (29)
                                                           1           
                                             K2kg             + K 2 kh 
                                                           h          
In general, we want the error E (t ) to converge "quickly" to zero (the measurement and the estimate
match as quickly as possible) so that the estimator can be used from the first measurements. For this,
all eigenvalues of A − KC must be negative real so that A − KC is asymptotically stable.
Calculation of eigenvalues:

 1
     + K1k g −          K1kh
g                                        1        1           1    Kk   Kk 
                               =  2 −   + K1k g + + K 2 kh  +    + 1 g+ 2 h
                    1                             h              h    g 
      K2kg            + K k −            g                    g h
                    h     2 h


                                    =  2 − a + b

 = a 2 − 4b
     a                  ai 
=        si   0 et  =       si   0
       2                    2

                                                     (            )
The asymptotic stability conditions are: (   0 )  a +   0 or (   0 )  ( a  0 ) .

Example 13:
The previous section proposed a control loop that assumes that the initial state variables values g ( t )
and h ( t ) are known (which is generally not the case since only the ouput P ( t ) is known ). Controlling
with an observer allows similar results to be obtained without these assumptions. In practice, the
physical trainer does not have to worry about the athlete's state of fatigue or fitness, as the observer
makes it possible to estimate the values reliably after a response time fixed by the choice of parameters
in the observer's gain matrix K (these parameters fix the observer's convergence dynamics).

A reference model of second-order response without overshoot is kept to ensure graduality in the
evolution of the load as in example 10 and it is desired that the closed-loop system responds as a first-
order time constant  d = 6days .

We have moreover simulated a "perturbation event". This event modifies the value of the performance.
This disturbance takes the form of a step (time 100) in the following simulation: we have imagined that
the athlete had a drop in performance that set in at a certain point in the season and persisted until

the end of the season, but we could have envisaged any type of disturbance, whether ephemeral or
lasting.

We also introduced a ramp as a setpoint signal in order to consider an objective of linear progression
of the athlete’s performance over time. As a consequence, to guarantee the precision performance, the
                                     dw(t )
control input is no more w(t ) but          .
                                      dt




                Fig. 15: Matlab schematic of the controlled system with state observer




Fig. 16: Response of the servo system with a conventional observer to a reference performance curve

It is the estimate of the state that enters the feedback loop, since g ( t ) and h ( t ) are not known in
practice. It can be seen that the observer plays its role well (Fig.17) and the real performance P ( t )

pursues the reference performance Pref ( t ) with zero static error. At instant 100, the performance
perturbation is detected and corrected with an increase on the load w ( t ) .




            Fig. 17: The estimation error converges to zero, the observer plays its role well.

    6. Model-based diagnostics and analytical redundancies
The next use we wish to mention of the dynamic behaviour model is the diagnosis of system
malfunctions. The idea is to predict a system malfunction before the consequences are manifest and
directly observable. In our example, the model will make it possible to highlight an inconsistency
between the measurements and the inputs of the system well before the behaviour of the athlete
becomes alarming for the human observer.
Model-based diagnosis means that one is able to compare process and model. This implies that a
symptom in this type of system is a deviation, called a residual, between the process and model
behaviour.
The measured variables of a system are often linked by a set of relationships that define the functional
behaviour of the system. The purpose of static redundancy is to find the algebraic relationships
between the instantaneous values of the measurements. In the linear case, the measurement vector
Y is related to the state vector X by:
Y ( k ) = CX ( k ) +                                                                            (30)

where  is the error vector and C the observation matrix.
If there is a parity matrix Y that verifies VC = 0 , then the measures are said to verify the parity
relations obtained by elimination of x : P = VY = V  .
Static redundancy therefore exploits the relationships between instantaneous or stabilized values of
observations of a physical system. This means that the output of one sensor can be reconstructed from
the other sensors. The appearance of an abnormal deviation of the residual is indicative of a failure.
If a dynamic model of the system is available, this residuals generation can be generalized as follows:
X ( k + 1) = AX ( k ) + BU ( k )

Y ( k ) = CX ( k )

                                  0           0      0..0 0 
 Y (k )   C                                               U (k ) 
                               CB         0      0..0 0                 
 Y (k + 1)   CA                CAB       CB      0..0 0   U (k + 1) 
 Y (k + 2)  =  CA2  X (k ) +                                                          (31)
                                                                             
                                                                        
                              CAr − 2 B CAr −3 B ..   0                 
 Y (k + r )   CAr                                         U (k + r − 1) 
                              CAr −1 B CAr − 2 B .. CB                  
                                                            
or in the presence of noise and simplifying the notations, (19) becomes:

Y ( k , r ) = C(r ). X ( k ) + B(r ).U (k , r ) +  (r )                                   (32)

The redundancy relations are obtained by multiplying the system by the parity matrix  as
.C(r ) = 0 with C(r ) the generalized observability matrix.
The generalized parity equations (which provide the residuals) then have the expression:

            →  ⎯→ ⎯                  ⎯→
 r 1  r r            r r  r 1
                               r 1         r 1
⎯→   ⎯  ⎯               ⎯ → ⎯→
                            .                                                            (33)
 P =  Y ( k , r ) − B(r ) U (k , r )  =  (r )

                   P =      C(r ) x ( k )
(note: we have     r 1
                                           ) (in our case the dimension of the state is 2, h and
                  ⎯→ ⎯⎯
                        r r   r 2
                             →⎯  ⎯   21
                                    →⎯→
g).
Note that not all these equations are necessarily independent, especially if r is large.
Example 14: Returning to the Banister model:

 dg (t )           1                     1         
 dt =  (t ) −  .g (t )                 −
                                             g
                                                 0 
                              g(t )                g (t )  + 1  (t )
                               =
                     g
                                                                
 dh(t ) =  (t ) − 1 .h(t )   h(t )   0       1   h(t )  
                                                − 
                                                                     1
 dt                                    
                   h                             h 
                                         
                                                                     B

                                                           A


                                                g (t ) 
P = k g .g (t ) − kh .h(t ) = ( k g     −kh )          = CX (t )
                                                h (t ) 
Then,

C = ( kg     −kh )

                      1                
                     −             0 
                                            
                                         =  − kg    kh 
CA = ( k g     −kh ) 
                         g
                                                           
                                     1             h 
                      0            −   g
                                    h 
More generally by associativity:

                         1 r                 
                       −                0 
                          g                  ( −1) k g    ( −1)
                                                                         r +1
                                                                                kh 
                                                         r

CAr = ( k g      −kh )                        =                                
                                                                                  
                                         1    g                 h
                                              r          r                r
                                                                                  
                        0              −  
                                        h  

                        1
CB = ( kg       − kh )   = k g − kh
                        1
                        1                                   1
                       −        0                         − 
CAB = ( k g      −kh ) 
                           g           1 = ( k      −kh ) 
                                                                g    kg k
                                                                    =− + h
                                       
                                   1   1                   1     g h
                                                  g

                        0       −                          − 
                                 h                         h 

                          1 r                                       1 r 
                        −                0                         −  
                           g                                        g    ( −1) k g ( −1)r +1 kh 
                                                                                           r
                                                   1
CAr B = ( k g     −kh )                           = ( kg   −kh )             =         +             
                                                                        1     g               hr     
                                                                                           r
                                          1    1
                                               r                                 r
                                                                                                            
                         0              −                         −  
                                         h                         h  
Depending on the values of r, the generated redundancy equations are not necessarily independent.
The basic principle is to start a residual generation with small r and increment.

We are looking for  ( r  r ) such that:

                                                        k g − kh            
                                                                            
                                                            k g kh          
   C                                                  −
                                                           g h             0 0
            11 12           ..     1r                                 0 0
   CA          22           ..
                                             
                                        2 r           k          kh                
  CA2  =  21
                                                           g
                                                               −             =  0 0  i.e, r 2 unknowns for 2r
            ..   ..           ..      ..            g
                                                            2
                                                                   h
                                                                      2
                                                                               .. 
                                                                               
   CAr −1   r1 r 2           ..     rr 
                                                                               0 0
                                                                                    
                                                ( −1) k g ( −1) kh 
                                                      r −1                r

                                                                           
                                                 g
                                                        r
                                                                       h r 
equations                                                                                                  (34)

If there are solutions other than the null matrix for  then:

 P =  Y ( k , r ) − B(r )U (k , r )  =  (r )

provides redundancy relationships between the measured inputs and outputs since the state has been
eliminated from the generated equations. Failure to verify these redundancy relationships by the
measurements acquired online will therefore be symptomatic of the occurrence of an anomaly that can
be linked to, for example, a risk of injury or exhaustion.

7. Modelling uncertainty in the fitness-fatigue model
In order to propose a complete panel of the contribution of the automatic tools to the sports sciences
and in particular, the analysis of the relation load/performance, we insisted on reserving a section to
the Kalman filter. This section about uncertainty in the Banister’s model merely takes up the articles
(Swinton et al., 2021). (Kolossa et al, 2017) also describes how the Kalman filter can be combined with
a state-space representation of a fitness-fatigue model to obtain better estimates of fitness and fatigue
with the incoming data. However, we give in appendix 2 the details of the calculations, which allow
understanding the steps of the construction of the Kalman filter stated in these articles. The standard
fitness-fatigue model does not attempt to model the uncertainty in the processes governing estimates
of fitness, fatigue and performance. There are some limited examples where estimates are updated
by applying constraints that link, for example, successive sets of parameter estimates via a least
squares algorithm (Busso et al., 2002). However, fitness-fatigue models can be expressed as linear
models in state space incorporating uncertainty. The recursive form of the standard fitness-fatigue
model can be respecified as a linear model in the state representation by incorporating additive noise
on the state to model uncertainty:

X n +1 = AX n + Bn + vn                                                                          (35)

where vn is the noise on the state characterized by a covariance matrix 2  2 which we will denote by
    g2  g ,h 
Q=         2 
                  and where the state of the system is not directly observed, but accessible by means
              
   g ,h  h 
of the indirect measurement of the performance:
Pn = CX n + n                                                                                    (36)

State noise vn describes random changes in state that escape the deterministic component involving
training and past fitness or fatigue. (Kolossa et al., 2017) noted that these random changes can be
considered as unmodeled athlete effort and additional characteristics that are not accounted for;  n
is the observed performance noise described by the measurement errors whose variance is noted  .
                                                                                                         2



Expressing the fitness-fatigue model in the state representation has the advantage of being able to
model uncertainty in the state variables and measured performance by making explicit the idea that
all models are necessarily bounded and contain uncertainty. The ability of the Kalman filter to operate
on quantities with statistical noise over time and to update itself iteratively can provide practitioners
with an effective resource for optimizing training prior to major events. The purpose of the Kalman
                                                         
filter is to generate an "a posteriori" state estimate X n based on the "a priori" estimate Z n of
deterministic behavior and observed performance Pn (related to the input charge n −1 ). The extent to
which the a priori estimate is updated depends on the relative importance of the state uncertainty to
the measurement uncertainty (the ratio of Q to  ). When the state uncertainty is large relative to
                                                    2

the measurement uncertainty, the "Kalman gain" will be high and the filter will give more weight to
the incoming performance data and relatively large corrections can be made to the a posteriori
estimate. On the other hand, when the measurement uncertainty is large relative to the state
uncertainty, little weight will be given to the incoming data and the correction to the initial a priori
estimate will be minimal.
More formally, the steps of the Kalman filter are expressed in the following recurrent procedure:
        1/ Calculation of the a priori estimate:

        
Z n = AX n−1 + Bn−1                                                                               (37)
                                                                                 
where X n−1 is the previous a posteriori state estimate or, in the case of 𝑛 = 1, X 0 is the initial state
which can be set to g(0) = ℎ(0) = 0 or still estimated.
        2/ Calculation of the Kalman gain (here a matrix 2 1 ) defined by:

K n = M nC T ( 2 + CM nC T )
                                −1
                                                                                                   (38)
                                          
where M n is the covariance matrix of X n which is iteratively updated. The Kalman gain scales the

                                                             (            ) , which describes the total
                                                                           −1
transformed matrix M nC T by multiplying it by the scalar  2 + CM nC T
variance of the state, plus the variance of the measurement.
        3/ Calculation of the a posteriori state estimate:

X n = Z n + K n ( Pn − CZ n )                                                                      (39)

The third stage of the Kalman filter is the correction stage where the a priori estimate Z n is updated
after observing the performance Pn . In our study, the Kalman gain K n is expressed as a 2 × 1 matrix,
so that the fitness and fatigue correction can be distinct and influenced by the state of each component
and the specified error covariance. The Kalman gain for each component is multiplied by a scalar that
is equal to the difference between the observed performance and the initial estimated performance
(i.e. the difference between the two). Thus, the greater the difference between the initial estimated
performance and the observed performance, the greater the correction.

        4/ Update of the covariance matrix of the a posteriori errors of the estimation M n

M n +1 = Q + AM n AT − AM nC T ( 2 + CM nC T ) CM n AT
                                                  −1



      = Q + AM n AT − AK nCM n AT                                                                  (40)
      = Q + A ( I − K nC ) M n AT

After the initialization, the update of M n governs the evolution of the Kalman gain over time and the
intensity of the filtering effect of the model.
The four stages of the Kalman filter can then be iterated, with the estimated state and performance
being updated based on the new training data and corrections applied when performance is measured.
Appendix 2 provides details of the calculations that establish these equations.

8. Conclusion
If the FFM model was designed to best account for the relationship between training load and sport
performance, the interpretability of the model since 1975 has been a more important criterion than
the accuracy of the simulations. This paper is not discussing the relevance of the model, but how to
use it.

The idea behind this model is to be able to determine the training that will maximize performance at
a pre-determined date, minimize athlete fatigue, or best distribute the load over time. However, the
sole use in simulation makes these issues inextricable combinatorial problems. Even though the
genesis of the FFM model lies in the mathematical formalism of the state representation, sports
scientists seem to have overlooked the functionalities offered by the state representation framework.

The previous questions should thus be related to the control of linear systems. There is no longer a
combinatorial problem associated with the search for the most suitable training for the objectives of
the coach or physical trainer, but simple algebraic resolutions. Similarly, this algebraic structure offers
tools for eliminating measurement noise, estimating fatigue and fitness even in the case of
disturbances or unknown initial values, and diagnosing the risks of injury or overtraining. These are all
functional opportunities that we wanted to highlight before Banister's model in 1975 and all the
models that have been developed from it until today were forgotten because sports science
researchers preferred the tools of machine learning... By abandoning some of the physiological
interpretation of the initial model, richer models could be constructed in the state representation
formalism, albeit at the expense of the physiological interpretation, but more precise and nevertheless
mathematically interpretable. Thus, the state representation could open up new horizons in terms of
controllability and diagnosability for coaches and physical trainers. This study tries to give a new scope
to this historical model. Furthermore, all the calculations that may seem complicated can be
automated with the Matlab simulation environment without having much expertise in control theory.
This article does not aim to solve the question of optimal training in practice, for that it would need to
be validated by specialists in physiology and sports science, it just proposes to take a fresh look at
training issues.

Machine learning will certainly outperform Banister's model in its original form, but the features
outlined in this study will be lost as will the interpretability of the model. We have therefore devoted
a first part of this study to show how easy it was, while keeping the mathematical formalism of the
state representation (and consequently the related functionalities), to make the model more complex
without any particular effort and while keeping not the physiological but the mathematical
interpretability. The conclusion of this study could be: before throwing away the Banister model, has
it been ensured that all its richness has been exploited?

References
Banister EW, Calvert TW, Savage MV, and Bach TM. (1975). A systems model of training for athletic
performance, Aust J Sports Med 7: 57–61.
Banister EW, Carter JB, and Zarkadas PC. (1999). Training theory and taper: validation in triathlon athletes.
Eur J Appl Physiol, 79: 182–191.
Banister EW and Hamilton CL. (1985). Variations in iron status with fatigue modelled from training in
female distance runners. Eur J Appl Physiol 54: 16–23.
Busso, T., Carasso, C., & Lacour, J. R. (1991). Adequacy of a systems structure in the modeling of training
effects on performance. Journal of Applied Physiology, 71(5), 2044-2049.
Busso T, Candau R, and Lacour JR. Fatigue and fitness modelled from the effects of training on
performance. Eur Journal of Applied Physiology 69: 50–54, 1994.
Busso T, Denis D, Bonnefoy R, Geyssant A, and Lacour JR. (1997). Modeling of adaptations to physical
training by using a recursive least squares algorithm. J Appl Physiol 82: 1685–1693.
Busso T, Häkkinen K, Pakarinen A, Carasso C, Lacour JR, Komi PV, and Kauhanen H. (1990). A systems
model of training responses and its relationships to hormonal responses in elite weight-lifters. Eur J Appl
Physiol 61: 48–54.
Busso T, Häkkinen K, Pakarinen A, Kauhanen H, Komi, PV, and Lacour JR. (1992). Hormonal adaptations
and modelled responses in elite weightlifters during 6 weeks of training. Eur J Appl Physiol 64: 381–386.
Busso, T., Benoit, H., Bonnefoy, R., Feasson, L. and Lacour, J-R. (2002). Effects of training frequency on
the dynamics of performance response to a single training bout. Journal of Applied Physiology 92:572-580.
doi:10.1152/japplphysiol.00429.2001.

Calvert T., Banister, E., Savage, M., Bach, T. (1976). A Systems Model of he Effects of Training on Physical
Performance, IEEE Transactions on Systems, Man, and Cybernetics, 6(2):94-102, doi: 10.1109.
Clarke, D.C. and Skiba, P.F. (2013). Rationale and resources for teaching the mathematical modeling of
athletic training and performance, Adv Physiol Educ., 37(2):134-52. doi: 10.1152/advan.00078.2011.
Gouba, E., Konfe, B.O, Nakoulima, O., Some, B., Hue, O. (2013). Applying a Mathematical Model to the
Performance of a Female Monofin Swimmer. Applied Mathematics, 4(12):1673–1681.
Hellard, P., Avalos, M., Lacoste, L., Barale, F., Chatard, J.C., Millet, G.P. (2006). Assessing the limitations
of the Banister model in monitoring training. J Sports Sci., 24(5):509-20. doi: 10.1080/02640410500244697.
Hemingway, B.S., Greig, L., Jovanovic, M., Ogorek, B, Swinton, P. (2021). Traditional and contemporary
approaches to mathematical fitness-fatigue models in exercise science: A practical guide with resources. Part
I. DOI 10.31236/OSF.IO/AP75J, SportR𝜒iv hosted preprint version 4.
Hemingway S. B. (2021). The utility of mathematical fitness-fatigue models for assisting with the planning
of physical training for sport: from in silico experiments employing synthetic data, lower-bound operational
conditions and model estimation, to the development of software resources for future research, PhD Thesis,
Robert Gordon University, Available from: https://doi.org/10.48526/rgu-wt-1603154.
Kolossa, D., Bin Azhar, M. A., Rasche, C., Endler, S., Hanakam, F., Ferrauti, A., & Pfeiffer, M. (2017).
Performance estimation using the fitness-fatigue model with Kalman filter feedback. International Journal of
Computer Science in Sport, 16(2), 117-129. https://doi.org/10.1515/ijcss-2017-0010.
Imbach, F., Sutton-Charani, N., Montmain, J., Candau, R, Perrey, S. (2022). The use of Fitness-Fatigue
models for sport performance modelling: conceptual issues and contributions from machine-learning, Sports
Medicine, 8(29), https://doi.org/10.1186/s40798-022-00426-x.
Piatrikova E, Willsmer NJ, Altini M, Jovanović M, Mitchell LJG, Gonzalez JT, Sousa AC, Williams S.
Monitoring the Heart Rate Variability Responses to Training Loads in Competitive Swimmers Using a
Smartphone Application and the Banister Impulse-Response Model. Int J Sports Physiol Perform, 16(6):787-
795. doi: 10.1123/ijspp.2020-0201. Epub 2021 Feb 9. PMID: 33561815.
Swinton, P., Hemingway, B.S., Rasche, C., Pfeiffer, M, Ogorek, B. (2021). Traditional and contemporary
approaches to mathematical fitness-fatigue models in exercise science: A practical guide with resources. Part
II. DOI (TBC), SportR𝜒iv hosted preprint version 1
                                                      ************

Appendix 1: Lyapunov's theorem and LQ optimal control3

Stability in the Lyapunov sense: The steady state X e = 0 is globally asymptotically stable if there is a
continuously differentiable function V ( X ) such that: 1. V ( 0 ) = 0 , 2. V ( X )  0, X  0 , 3.
V( X )  0, X  0 and 4. V → − when X →  .

                   dX (t )
The system X =             = AX ( t )          (1) is globally asymptotically stable if all eigenvalues of A are
                      dt
strictly negative, i.e., i = 1,..., n, Re ( i ( A ) )  0 .

Lyapunov's theorem on the stability of linear systems states that the system defined by equation (1) is
asymptotically stable if and only if for any symmetric positive definite matrix Q , there exists a positive
definite matrix P satisfying Lyapunov's equation: A P + PA + Q = 0 (2)
                                                                T




3
    This appendix is a synthesis inspired by the reference https://pagespro.isae-supaero.fr/IMG/pdf/cours_note2.pdf

             Sufficient condition: let the Lyapunov function be a candidate V ( X ) = X PX then:
                                                                                            T




  ( X ) = X T PX + X T PX = X T PAX + X T AT PX = X T ( PA + AT P ) X .
V

Let Q be a positive definite matrix, if P is a positive solution of (2) then:

                          ( X ) = − X T QX  V ( X )  0, X  0 .
V ( X )  0, X  0 and V

Therefore, according to the general theorem, the system is asymptotically stable.

             Necessary condition: for any given pair ( A, Q ) , the equation (2) with unknown P may not
admit a unique solution, but if A is stable then the Lyapunov equation admits a unique solution:
         
P =  e A t Qe At dt since:
               T

      0



                                                                       (
                                                                     d AT t At
                                                                                 )
                                                                                             
AT P + PA =  AT e A t Qe At dt +  e A t Qe At Adt =                  e Qe dt = e A t Qe At  = 0 − Q = −Q
                            T                  T                                      T

                      0                   0                        0 dt                       0

because e
               At
                    → 0 when t →  if A is stable.
In what follows on the Linear-Quadratic (LQ) control, we use a variant of the stability condition: let A
be a stable matrix then P solution of (2) is positive definite if Q is positive definite.

The LQ command

                                 X ( t ) = AX ( t ) + BU (t )
Let the linear system be 
                                 Y (t ) = CX (t )

The state feedback control that stabilizes the system and minimizes the LQ criterion:
     +                                            +
J =  [Y T (t )QY (t ) + U T (t ) RU (t )]dt =  [ X T (t )QX X (t ) + U T (t ) RU (t )]dt with R  0, Q  0 and
     0                                              0

R  0, Q  0 and QX = C QC , is written:
                                  T



U (t ) = − K c X ( t ) with Kc = R −1BT Pc and Pc a positive solution to the Ricatti equation:

Pc A + AT Pc − Pc BR −1BT Pc + Qx = 0 .

Then we have: J min = X T (0)QX X (0) .



Proof:

The dynamics of the closed loop system on the control law U (t ) = − KX ( t ) obeys the equation:
X ( t ) = ( A − BK ) X ( t ) .

The autonomous answer of X ( t ) is then written: X ( t ) = e f X 0 with Af = A − BK and X ( 0 ) = X 0
                                                                           A t



The criterion J becomes:

      +
                                                 + ATf t                    
J =  [ X (t )QX X (t ) + U (t ) RU (t )]dt = X   [e (QX + K T RK ) e f ]dt  X 0 = X 0T PX 0
               T                          T             T              A t
                                                        0
    0                                           0                            
           +

                [e ( QX + K RK ) e ]dt .
                           AT t               A t
with P =           f        T      f


               0


The constraint A f stable means that P verifies the Lyapunov equation:
ATf P + PAf + Qx + K T RK = 0

Moreover P  0 as J = X 0T PX 0 and J  0 X 0 (quadratic criterion).

Let K c be the optimal value of K which minimizes J and Pc the corresponding solution of the Lyapunov
equation:

( A − BKc ) Pc + Pc ( A − BKc ) + Qx + KcT RKc = 0
                   T
                                                                (3)

Consider a variation K around K c ; let K = K c + K , then it results in a variation P around Pc , and
P = Pc + P which verifies:

( A − B ( K + K )) ( P + P ) + ( P + P ) ( A − B ( K + K )) + Q + ( K + K ) R ( K + K ) = 0
                                  T                                                    T
                   c                  c             c       c              x   c             c

                                                                                                  (4)

K c is the optimal value in the sense of the criterion J if and only if the criterion increases for any
variation K around K c , i.e.:

P  0 K / A − B ( K c + K ) stable.

(if K is such that A − B ( K c + K ) is unstable, then the criterion becomes infinite).

Subtracting (3) from (4) gives:

( A − B ( K + K )) ( P + P ) + ( P + P ) ( A − B ( K + K )) + Q + ( K + K ) R ( K + K )
                                  T                                                    T
                   c                  c             c       c              x   c             c


− ( A − BK c ) Pc + Pc ( A − BK c ) + Qx + K cT RK c = 0
                       T



Or:

( A − BK ) P + P ( A − BK ) + K T ( RK c − BT Pc ) + ( RK c − BT Pc ) K + K T RK = 0
               T                                                       T




This is a Lyapunov equation. ( A − BK ) being stable, P is positive if and only if:

K T ( RK c − BT Pc ) + ( RK c − BT Pc ) K + K T RK  0 K
                                                    T




Now K RK  0 K because R  0 and it is therefore necessary that:
           T



RKc − BT Pc = 0 or Kc = R −1BT Pc .

If we transfer this equation to (3), we obtain the Ricatti equation:

( A − BR B P ) P + P ( A − BR B P ) + Q + ( R B P ) RR B P = 0
             −1   T       T                      −1   T                         −1   T       T       −1   T
                      c       c   c                       c           x                  c                    c
                                  −1
 Pc A + A Pc − Pc BR B Pc + Qx = 0
                  T                    T




                                       0         U                                               X                Y
                                             +                B             +            ∫                C

                                                                                         A
                                                                          -Kc
                                                 Schematic diagram of LQ control


                                                              ************

Appendix 2: Kalman Filter Recurrence Equations4

Notations and preliminary results.

Let us consider two random vectors X  and Y  . The vector Y corresponds to the vector of
                                                                  n                  m

measurements and X to the state to be estimated.

An estimator is a function  (Y ) that is supposed to give an estimate of X knowing the measure Y .

The analytical expression for such an estimator is generally not easy to obtain and we generally prefer
to limit ourselves to linear estimators. A linear estimator is a linear  →
                                                                          m   n
                                                                                function of the form:

X = KY + b

where K  nm and b  
                                       n
                                           . The idea is to find a good K and a good b from the sole knowledge of
the first order moments X , Y and the second order moments  x ,  y ,  xy .

The estimation error is:
        
 =X −X
The estimator is said to be unbiased if E (  ) = 0 . It is said to be orthogonal if E  YT = 0 5 with               (   )
Y = Y − E (Y ) = Y − Y .

Theorem: Let be two random vectors X and Y . There is a unique orthogonal unbiased estimator and
it is given by:

X = X + K (Y − Y ) with K =  XY Y−1

K =  XY Y−1 is called the Kalman gain.



4
    This appendix is a synthesis inspired by the reference https://www.ensta-bretagne.fr/jaulin/poly_kalman.pdf
5
    The name comes from a scalar product on the space of random variables: a , b = E ( ( a − a ) ( b − b ) ) .

Indeed,
            
               (           )
E (  ) = E X − X = E ( KY + b − X ) = KE (Y ) + b − E ( X ) = KY + b − X

The estimator is unbiased if E (  ) = 0 or: b = X − KY

In this case:
       
 = X − X = KY + b − X = KY + X − KY − X = KY− X with Z = Z − Z
The estimator is orthogonal if:

  (        )
E  Y
      T
                           ((                   ) )           (   )
        = 0  E KY − X Y T = 0 E KYY T − XY T = 0  K Y −  XY = 0  K =  XY Y−1


Thus, we have:

X = KY + b = KY + X − KY = X + K (Y − Y ) = X +  XY Y−1 (Y − Y )

The covariance matrix of the error of the linear orthogonal unbiased estimator is:
 =  X − K YX

Indeed:

 = E (  T ) = E KY  )( KY − X ) )
                           ((                             T
                       −X

      = E ( ( KY
                 − X )(Y K − X ) )
                                T       T        T



      = E ( KYY   K − XY K − KYX + XX )
               
                   T   T            T       T         T       T




Or:  = K Y K T −  XY K T − K YX +  X

In the case where the estimator is orthogonal, K =  XY Y−1 and we obtain:  =  X − K YX

There is no unbiased linear estimator that gives a smaller covariance matrix on the error   than that
given by the orthogonal estimator.
Application to linear filtering
Let us assume that two quantities X and Y are related by the relationship:

Y = CX + 

where  is a centered random vector, uncorrelated with X. The covariance matrices of X and  are
denoted  X and   . The best-unbiased linear estimator for X is sought.

We have:

Y = CX +  = CX

            (
Y = E (Y − Y )(Y − Y )
                                T
                                    ) = E ((CX +  − CX )(CX +  − CX ) )          T




            ((          )(               ))        (       )        (
                           = CE XX T C T + CE X  T + E  X T C T + E (  T )) (                )
                         T
              +  CX + 
       = E CX
                                                                        =0              =0

or: Y = C X C T +  

                (   )        ( (              ))       (                     ) (             )        (        )
                           T
 XY = E XY T
              = E X CX +  = E XX T C T + X  T = E XX T C T + E X  T
         
                                                                                                          =0

or:  XY =  X CT .
The best-unbiased estimator for X can then be obtained from  X ,   , C , X using the following
formulas:
                               
           1) Estimated: X = X + KY
           2) Covariance of the error:  =  X − K YX =  X − KC X
           3) Innovation factor: Y = Y − CX
           4) Covariance of innovation: Y = C X C T +  
           5) Kalman gain: K =  X C T Y−1

Consider the following dynamic system:

 X k +1 = AX k + U k +  k

 Yk = CX k +  k

where  k and  k are mutually independent and white Gaussian random signals6 in time. The Kalman
filter alternates two phases: correction and prediction. To understand the mechanism of such a filter,
let us place ourselves at the time k and suppose that we have already processed the measurements
Y0 , Y1 ,..., Yk −1 . At this stage, the state vector is a random vector X k / k −1 (at the time k and the
                                                                                                               
measurements have been processed up to k − 1 ). This random vector is denoted X k / k −1 and the
associated covariance matrix is  k / k −1 .

Kalman filter recurrence equations
                                                               
    Predicted estimate:                                        X k +1/ k = AX k / k + U k
    Predicted covariance:                                       k +1/ k = A k / k AT +  k
                                                               
    Corrected estimate:                                        X k / k = X k / k −1 + KkYk

    Corrected covariance                                        k +1/ k = ( I − K k C )  k / k −1
                                                                           
    Innovation                                                 Yk = Yk − CX k / k −1

    Innovation covariance                                      Sk = C  k / k −1C T +  k

    Kalman gain:                                               Kk = k / k −1CT Sk −1



6
    White means that the vectors  k and  k are independent of each other.
                                     1        2
