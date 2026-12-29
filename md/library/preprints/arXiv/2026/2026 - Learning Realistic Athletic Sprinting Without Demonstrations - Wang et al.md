<!-- source: library/preprints/arXiv/2026/2026 - Learning Realistic Athletic Sprinting Without Demonstrations - Wang et al.pdf -->
<!-- item: https://arxiv.org/abs/2609.11083 -->
<!-- authors: William Wang, Nicholas Bianco, Guy Tevet, Jennifer Hicks, C. Karen Liu, Scott Delp, Kayvon Fatahalian -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-29; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Learning Realistic Athletic Sprinting Without Demonstrations

                                         Learning Realistic Athletic Sprinting Without Demonstrations
                                         WILLIAM WANG, Stanford University, USA
                                         NICHOLAS BIANCO, Stanford University, USA
                                         GUY TEVET, Stanford University, USA
                                         JENNIFER HICKS, Stanford University, USA
                                         C. KAREN LIU, Stanford University, USA
                                         SCOTT DELP, Stanford University, USA
                                         KAYVON FATAHALIAN, Stanford University, USA
arXiv:2609.11083v1 [cs.GR] 10 Sep 2026




                                         Fig. 1. Our system produces biomechanically accurate, “near visually realistic” motion for high-speed athletic locomotion tasks (left to right: hurdles, carioca,
                                         100m dash). Motion control policies train from scratch in less than a day on a single GPU. No demonstrations were used to train the policies. Training is
                                         guided entirely by task-specific episode termination conditions and a reward that maximizes speed while avoiding pain. Red denotes higher muscle activation.

                                         We present a muscle-driven simulation system for generating biomechani-                      1   Introduction
                                         cally accurate motion for high-speed athletic locomotion tasks that does not                 Generating realistic human motion from policies trained with deep
                                         require motion demonstrations. Our approach integrates state-of-the-art
                                                                                                                                      reinforcement learning (DRL) has proven difficult without the aid of
                                         biomechanical athlete models into a new, high-performance GPU simulator
                                         capable of running at 1000× real-time. High-throughput simulation enables
                                                                                                                                      human demonstrations [Feng et al. 2023; Lee et al. 2019, 2014; Wang
                                         large-batch reinforcement learning to train control policies that operate                    et al. 2022a; Zuo et al. 2024] (e.g., grounding the policy through re-
                                         directly in the model’s high-dimensional muscle excitation space, and are                    wards that penalize deviation from data or limiting actions through
                                         guided only by task-specific episode termination conditions and a reward                     a learned motion prior). Works pursuing realistic motion synthesis
                                         that encourages maximizing speed while reducing forces needed to respect                     without demonstrations typically combine biomechanically moti-
                                         joint limits. These policies train within a few hours on a single GPU and                    vated, muscle-driven simulation models with complex control poli-
                                         generate “near visually realistic” motions for complete athletic activities                  cies that explore the high-dimensional space of muscle activations
                                         such as a full 100-meter sprint or performing popular athletic locomotion                    and highly-engineered reward functions that embody principles or
                                         drills like side-shuffling, backpedaling, and carioca. The generated sprinting               desirable gait properties. Even so, synthesis of “near visually realis-
                                         motions also exhibit strong agreement with experimental data captured
                                                                                                                                      tic” motion has only been demonstrated for non-athlete models for
                                         from sprinters.
                                                                                                                                      tasks such as walking or jogging [Geijtenbeek et al. 2013; Kim and
                                                                                                                                      Lee 2025; Schumacher et al. 2025; Wang et al. 2012].
                                                                                                                                         In this paper, we use DRL to train closed-loop control policies
                                                                                                                                      that yield biomechanically accurate, near visually realistic human
                                         Authors’ Contact Information: William Wang, wyw1@stanford.edu, Stanford Uni-                 motion for a range of high-effort athletic locomotion activities, such
                                         versity, Stanford, California, USA; Nicholas Bianco, nbianco@stanford.edu, Stanford
                                         University, Stanford, California, USA; Guy Tevet, guytevet@stanford.edu, Stanford
                                                                                                                                      as sprinting a full 100-meter dash from start to finish, or perform-
                                         University, Stanford, California, USA; Jennifer Hicks, jenhicks@stanford.edu, Stanford       ing popular locomotion drills like side-shuffling, backpedaling, and
                                         University, Stanford, California, USA; C. Karen Liu, ckliu38@stanford.edu, Stanford          carioca at speed. Our method does not require access kinematic mo-
                                         University, Stanford, California, USA; Scott Delp, delp@stanford.edu, Stanford Univer-
                                         sity, Stanford, California, USA; Kayvon Fatahalian, kayvonf@cs.stanford.edu, Stanford        tion data during training, trains policies that operate directly in the
                                         University, Stanford, California, USA.


                                                                                                                                  1

model’s high-dimensional muscle excitation space, and guides opti-                  controllers [Yin et al. 2007]. More biologically-inspired approaches
mization solely by task-specific episode termination conditions and                 include learning realistic joint torque actuation limits [Jiang et al.
a reward that encourages maximizing speed while reducing forces                     2019] and optimizing hand-crafted objectives that encourage specific
needed to respect joint limits.                                                     motion properties such as encouraging symmetric motion or energy
   Our results emerge from the integration of three key ideas. First,               minimization [Abdolhosseini et al. 2019; Yu et al. 2018].
we construct a full-body musculoskeletal model of a human athlete                      One avenue for increasing motion realism is to increase the fi-
by extending state-of-the-art models from the biomechanics com-                     delity of human simulation with muscle-driven biomechanical mod-
munity and calibrating them to match the anthropometry (strength                    els. For example, more biomechanically accurate models have re-
and size) of an international-competition level sprinter. Second, we                peatedly improved the quality of tracking and animation for the
implement our musculoskeletal model in a new high-performance,                      upper body [Lee et al. 2009], hands [Sueda et al. 2008; Xu et al. 2026],
GPU-accelerated batch simulator that produces training experience                   and spine [Keller et al. 2023; Lee et al. 2023]. Greater biomechanical
at 1000× real-time. Finally, we leverage the abundance of simulated                 accuracy has likewise enabled more natural demonstration-free gait
experience by employing recent offline-RL techniques designed for                   generation; however, much of this work has relied on simplified,
humanoid control in large-batch settings (FastTD3) to train control                 low-degree-of-freedom models [Bunz et al. 2025; Geijtenbeek et al.
policies for the high-dimensional action space of the human athlete                 2013; Wang et al. 2012].
model (136 musculotendon units). While none of these three compo-                      Recent efforts to generate motion using more comprehensive hu-
nents is particularly novel in isolation, their integration into a single           man musculoskeletal models with hundreds of muscles [Wang et al.
system enables control policies that yield motions that not only                    2022b; Zuo et al. 2024] have had to address challenges of learning
depict near realistic looking athlete performance, but also match                   control policies for high-dimensional, overactuated control spaces.
international-competition-level athletes in terms of both biome-                    A significant body of work has gone into developing motion-specific
chanical and task performance metrics. Task-specific policies can be                hierarchical control policies [Feng et al. 2023; Lee et al. 2019; Wang
trained from scratch in only a few hours on a single GPU, making                    et al. 2022a], for the simpler problem of tracking reference mo-
it a practical system to support future work in the synthesis and                   tion. Concurrently, several advancements in reinforcement learning
analysis of human motion.                                                           have increasingly focused on scaling training algorithms to high-
   Specifically, our work makes the following contributions:                        dimensional action spaces domains [Berg et al. 2024; Chiappa et al.
    • A full-body musculoskeletal model calibrated to the anthro-                   2023; He et al. 2024; Kim and Lee 2025; Schumacher et al. 2023; Wei
      pometry of an international-competition level sprinter that                   et al. 2026].
      is designed to be capable of carrying out a range of athletic                    Thus far, there has not been success in training policies for full-
      locomotion tasks at high speed.                                               body realistic motion generation without motion reference. The
    • The first system capable of using DRL to generate near realis-                closest work to ours, Schumacher et al. [2025], achieves biomechan-
      tic motion for high-speed athletic locomotion tasks without                   ically realistic gait using Hyfydy [Geijtenbeek 2021] (a CPU-based
      access to human demonstrations.                                               simulator which shares similar design goals to Bolt). However, the
    • A new open-source simulator, Bolt, that implements state-                     model represented the strength and range of motion of a “typical”
      of-the-art biomechanical models (such as our sprinter model)                  human, rather than an athlete, and only walking and low-speed
      in a high-throughput GPU-based implementation.                                running were demonstrated. Highly dynamic activities pose an addi-
                                                                                    tional challenge for demonstration-free simulation, as they expose,
  Bolt, the full-body model, and RL integrations, are available open                for example, limitations in musculoskeletal models as joints reach
source at bolt-simulator.github.io.                                                 larger ranges of motions and muscles approach their maximum
                                                                                    force output.
2   Related Work
The majority of work in physically-based motion generation re-
lies on access to recorded motion data to produce realistic control                 3   Musculosketal Model of a Sprinter
policies. Demonstrations are used as reference trajectories for imita-              Our goal is to synthesize realistic, international-competition-level
tion [Luo et al. 2023; Peng et al. 2018; Tevet et al. 2025], to train a prior       athletic motion for the set of locomotion tasks featured in Table 1.
that encourages naturalistic motion [Mu et al. 2026; Peng et al. 2021;              These tasks represent popular track-and-field sprinting events (100m
Zhang et al. 2025], to initialize policies before task-specific train-              dash, hurdles) and common athletic footwork training drills. We also
ing [Lee et al. 2019; Tessler et al. 2024], and to learn low-dimensional            add a standing vertical jump as an additional task (see section B).
latent spaces that constrain the action space [Ling et al. 2020; Luo                   To simulate athletic movement, we created a musculoskeletal
et al. 2024a,b; Peng et al. 2022]. While effective, these methods are               model of an international-competition level sprinter based on a
limited to generating motion that resembles the demonstrations on                   previously published lower-body sprinting model [Haralabidis et al.
which they depend. Furthermore, even visually plausible motion                      2025, 2021]. We improved on the original model by adding upper-
carries no guarantee of biomechanically fidelity, a requirement for                 body musculature and calibrating the model’s muscle parameters
motion synthesis used in fields like medicine or sports science.                    to support a wide variety of movement tasks.
   In contrast, demonstration-free approaches pursue visual realism                    Our full-body model is 1.79m tall, weighs 75.3 kg, and consists
by encoding motion principles in the design of activity-specific                    of 31 DOFs, 136 muscle-tendon units, 24 bodies, and 27 collision
state machines [Hodgins et al. 1995] or manually designing gait                     objects (Fig. 2). Unlike in much prior work, the model includes

                                                                                2

Table 1. Descriptions of our athletic locomotion tasks and associated termination conditions. Termination conditions describe the footwork or body positioning
requirements of the task. All tasks terminate if the sprinter falls (pelvis drops below a certain height) or leaves their assigned lane on a standard-size track.


   Task                     Task Description                                                             Additional Termination Conditions
   100m Dash                Start from blocks and maximize velocity along the track
   Hurdles                  Maximize velocity subject to hurdles (height varying between 0.7
                            to 1.0 meters) spaced 9.14m apart
   Uphill Sprint            Maximize velocity up a 30◦ incline
   Running the Bend         Maximize velocity along the curve of 400m track
   Backpedal                Maximize velocity along the track while facing backward                      Orientation of pelvis not within 15◦ of the −𝑥
                                                                                                         direction (+𝑥 is the direction of the track lane)
   Side-Shuffle             Maximize velocity along the track while facing sideways                      Orientation of pelvis not within 30◦ of the +𝑧
                                                                                                         direction (+𝑧 is lateral direction)
   One-legged Hop           Maximize velocity along the track without the left foot touching             Left foot touches the ground
                            the ground
   Carioca/Grapevine        Maximize velocity along the track while facing sideways. Lagging             Orientation of pelvis not within 45◦ of the +𝑧
                            foot repeatedly crosses the lead foot, alternating front and back            direction or violates order of crossing


physiological joints actuated by muscles with elastic tendons. While                   Contraction Dynamics. Each Hill-type muscle model defines a set
our model features fewer degrees of freedom and muscles than                        of “characteristic curves” which define the relationships between
recent works that employ muscle-driven models to track a variety                    force production and fiber or tendon state: the active force-length
of human motions [Lee et al. 2019; Zuo et al. 2024], we designed a                  curve 𝑓 𝐿 , active force-velocity curve 𝑓 𝑉 , fiber passive force-length
model with the appropriate level of detail to perform the range of                  curve 𝑓 𝑃𝐸 , and tendon force-length curve 𝑓 𝑇 . Each characteristic
high-speed athletic locomotion tasks.                                               curve takes as argument dimensionless fiber and tendon quantities
   We first provide a brief introduction to muscle modeling followed                and produces dimensionless force and therefore can be scaled by a
by a description of the lower- and upper-body components of the                     small set of fixed parameters to represent a wide variety of human
sprinter model. We refer the reader to Uchida et al. [2021] and                     and animal muscles. Our implementation of the Hill-type muscle
Millard et al. [2013] for more detailed descriptions of these models.               uses the characteristic curves described in De Groote et al. [2016].
                                                                                       We implement the damped Hill-type model described in Millard
3.1   Muscle-Tendon Modeling                                                        et al. [2013], in which the total contractile force of a fiber 𝑓 𝑀 is:
Our sprinter model is driven by Hill-type muscles [Hill 1938], a                                                                                         
model of muscle-tendon systems widely used in both the biome-                                   𝑓 𝑀 = 𝑓0𝑀 𝑎𝑓 𝐿 ( ℓ˜𝑀 )𝑓 𝑉 (𝑣˜ 𝑀 ) + 𝑓 𝑃𝐸 ( ℓ˜𝑀 ) + 𝛽 𝑣˜ 𝑀
chanics and computer animation communities. A muscle-tendon
unit is comprised of a muscle fiber, which generates active force, and              where 𝑎 is the current muscle activation, ℓ˜𝑀 is the normalized fiber
an elastic tendon in series. The state of a muscle is driven by two                 length, 𝑣˜ 𝑀 is the normalized fiber velocity, 𝑓0𝑀 is the muscle’s maxi-
dynamical equations: activation dynamics, which models the delay                    mum isometric force, and 𝛽 is the fiber damping coefficient.
between neural excitation and the activated state of the muscle, and                   When modeling compliant tendons, the tendon force must remain
contraction dynamics, which models how the contracting muscle                       in equilibrium with the muscle fiber according to:
fiber and stretching tendon remain in force equilibrium. Since mus-
cle activation is an input to contraction dynamics, we first begin                                          𝑓 𝑀 cos 𝛼 − 𝑓0𝑀 𝑓 𝑇 ( ℓ˜𝑇 ) = 0
with a description of activation dynamics.
                                                                                    where ℓ˜𝑇 is normalized tendon length and 𝛼 is the muscle’s penna-
  Activation Dynamics. Our simulation framework controls neural                     tion angle, or the angle at which muscle fibers are oriented relative
excitations directly and utilizes activation dynamics to model the                  to the tendon. Tendon force is then transmitted to the bone based on
delay between the neural excitations 𝑢 and muscle activations 𝑎. We                 the geometric state of the musculotendon unit. Modeling compliant
implement the first-order activation dynamic model described in                     tendons requires storing the state of the muscle fiber and solving for
Millard et al. [2013]:                                                              the equilibrium equation above at each simulation time step. Under
                                    (
       𝑑𝑎      𝑢 −𝑎                  𝑡 act (0.5 + 1.5𝑎)    𝑢 >𝑎                     a rigid tendon assumption, no equilibrium solve is needed and the
           =           , 𝜏 (𝑎, 𝑢) =                                                 force produced by the muscle fiber along the tendon, 𝑓 𝑀 cos 𝛼, is
       𝑑𝑡     𝜏 (𝑎, 𝑢)               𝑡 deact /(0.5 + 1.5𝑎) 𝑢 < 𝑎
                                                                                    applied directly to the bone.
with time constants for activation 𝑡 act and deactivation 𝑡 deact set to               While it is common to assume rigid tendons in graphics appli-
the recommended 10 ms and 40 ms, respectively.                                      cations for numerical stability, we model elastic tendons with the

                                                                                3

                                                                                  located under the forefoot), we raised the position and reduced the
                                                                                  friction coefficients of this sphere. We found this modification dis-
                                                                                  couraged policies from heel-striking and taking advantage of the
                                                                                  unrealistic leverage the original sphere created.
                                                                                     Upper Body. The model from Haralabidis et al. [2025] only con-
                                                                                  tains muscles for the lower body, relying on torque actuation for the
                                                                                  upper extremity. Therefore, we extend the model by adding shoulder
                                                                                  and elbow musculature based on thoracoscapular model described
                                                                                  in Seth et al. [2019]. Since our focus was on high-performance sprint-
                                                                                  ing tasks, our model does not include degrees of freedom for the
                                                                                  scapula, forearm pronation, or articulation of the hands. In addition,
                                                                                  we updated the muscle paths and wrapping surfaces in the upper ex-
                                                                                  tremity muscles to better match the experimental moment arm data
                                                                                  in Ackland et al. [2008] (see section C). Similar to the lower-body
                                                                                  muscles, without tuning, the model generated unrealistic passive
Fig. 2. Our full-body musculoskeletal model (1.79m; 75.3 kg; 136 muscle-          forces in the upper-extremity at the range of motions needed for
tendon units), posed in Usain Bolt’s iconic victory stance. Hunt-Crossley         the highly dynamic tasks we were interested in. Therefore, passive
contact-spheres used to model the foot-ground contact are shown in translu-       force contributions from muscles were significantly reduced and
cent blue. Note: muscle-wrapping is not rendered.                                 compensated by light stiffness (5 N m rad-1 ) in the upper extremity
                                                                                  joints.
goal of physical accuracy, since elastic tendons are necessary to
                                                                                  4   Control
accurately model energy storage and release [Hicks et al. 2015].
                                                                                  We seek a scalable strategy for training motion control policies for
3.2   Sprinter Model                                                              a variety of high-speed locomotion tasks. Consequently, we adopt a
   Lower Body. The lower-body of our sprinter model is based on                   strategy of keeping our training recipes, control policy networks,
the model described by Haralabidis et al. [2025, 2021], which was                 and reward functions as simple as possible and instead lean on
obtained by scaling a generic musculoskeletal model [Hamner et al.                optimization over exceptionally large amounts of biomechanically
2010] according to the anthropometric properties of an international-             accurate simulation experience as the primary vehicle to achieve
competition level sprinter. The segment lengths were scaled to                    realistic motion. The result is a system that employs simple rewards
match experimentally measured markers, and the maximum isomet-                    and large-batch offline RL to train task-specific control policies (rep-
ric forces of muscles were doubled (compared to a generic model)                  resented by simple MLPs) that directly generate muscle excitations.
to better represent the muscle capacity of an elite-level sprinter.                  Observation Space. The policy’s observation space consists of
   The sprinter model includes a rotational spring at the toe joints              the global root position (excluding distance in the direction of the
with a stiffness (65 N m rad-1 ) to model the combined passive prop-              lane), the joint positions and velocities in generalized coordinates,
erties of sprinting spikes and the forefoot [Haralabidis et al. 2025].            muscle activations, and muscle fiber lengths. We make small activity-
Foot-ground contact is modeled using seven Hunt-Crossley contact                  specific extensions to this observation space when observations are
force elements [Hunt and Crossley 1975], represented geometrically                fundamental to the activity. For example, we augment the observa-
as spheres, attached to the bottom of each foot. We used the contact              tion spaces for the hurdles (the policy receives height and distance
parameters previously calibrated for sprinting in Haralabidis et al.              to the upcoming hurdle), running the bend (the angular coordinate
[2021], including the contact sphere locations which accounted for                of the athlete’s position when projected onto the track plane), and
the length of track-shoe spikes.                                                  carioca (a state variable is required for full environment observ-
   The original lower-body model was designed for simulation within               ability denoting whether the lagging foot should cross in front or
narrow ranges of motion centered around sprinting motions and had                 behind).
not been calibrated for broader movement patterns. We made adjust-
ments to facilitate simulation of a wider variety of locomotion tasks.               Action Space. We eschew more complex hierarchical control strate-
First, we identified several muscles whose passive forces were not                gies, such as those that separate kinematic target generation from
calibrated at the wider ranges of motion. For example, we found that              low-level muscle activations [Feng et al. 2023; Wang et al. 2022a].
the quadratus femoris muscle produced implausibly high passive                    Instead, we train policies that directly output the neural excitations
forces during large hip rotations, leading to excessive hip rotation              (at 30 Hz) for the 136 muscles.
during the swing phase of a sprint. Additionally, we modified one of                Reward Function and Episode Termination. We employ the follow-
the contact spheres under the heel, which provided unrealistically                ing reward function for all tasks:
high leverage and friction. The original model added this sphere
to prevent heel depression, but unlike the contact spheres, it had                                    𝑟 = 𝑟 speed − 𝑤 pain𝑟 pain + 𝑟 alive
not been tuned to experimental ground reaction forces. To more                    where 𝑟 speed is the velocity of the agent in the direction of the track.
accurately approximate track spikes (for which the spike plates are               For example, when training a policy to run the 100m dash, 𝑟 speed

                                                                              4

Fig. 3. When performing a 100m dash, the simulated sprinter’s gait features characteristics common to sprinters, such as toe striking (second and sixth
snapshot), high hip flexion (third and fourth snapshots), and straightening of the leading leg leading up to contact (first and fifth snapshot). The snapshots
depict half of a gait cycle.


is the forward velocity of the center of mass: 𝑟 speed = 𝑣 com, x . To               When training a policy to perform hurdles, we used a curriculum
prevent the athlete from over-extending past joint limits, we define              to assist in policy optimization by first training the policy with
𝑟 pain as the sum of the magnitudes of the corrective torques over                hurdle heights that gradually increased along the track. Additionally,
                                   Í
each of the joint limits: 𝑟 pain = 𝑖 𝜏limit,𝑖 , which is commonly used            when training the 100m dash, we first optimized a policy without
in biomechanical simulations to model avoiding injury/ligament                    the block start (initializing the model on the starting blocks prevents
strain [Ong et al. 2019; Schumacher et al. 2025; Van Wouwe et al.                 randomization of the starting configuration) and then quickly fine-
2024]. The joint limit model is described in section D. Finally 𝑟 alive           tuned to the full dash with the block start. The policies for the
rewards the agent with a fixed value for not triggering the task’s                remaining tasks were all trained from scratch. Across all tasks,
termination conditions (see Table 1).                                             combining FastTD3 with our high-performance parallel simulator
    Since we focus on maximum-effort tasks (high speed locomotion),               yielded polices that generate near-realistic athletic motion in under
we do not include energy minimization or metabolic cost terms                     a day on an NVIDIA RTX 6000 PRO GPU.
typically used to train controllers for low-effort motions such as
walking or slow jogging [Ong et al. 2019; Schumacher et al. 2025;
Van Wouwe et al. 2024; Wang et al. 2012]. We also avoid terms
that impose motion kinematics priors, such as symmetry, since we                  5    GPU-Simulator Implementation
seek general rewards that are applicable to a broad range of tasks,               To facilitate use of simple policy optimization strategies, we re-
including those where symmetry is not desirable (e.g, running a                   quired a musculoskeletal simulator capable of generating experi-
curve of the track, jumping on one leg, carioca).                                 ence at high throughput. We therefore developed a new large-batch
    Finally, we define the rules of the task via different episode termi-         GPU simulator, called Bolt, capable of simulating OpenSim muscu-
nation conditions (see Table 1), such as the one-legged hop task, in              loskeletal models at high throughput. Bolt, implemented in NVIDIA
which termination occurs when the left foot touches the ground.                   Warp [Macklin 2022] runs thousands of independent environments
                                                                                  concurrently on a single GPU. Since our sprinter model is based on
                                                                                  an OpenSim model that has been calibrated to yield biomechanically
   Policy Training. We train task-specific policies implemented by a              accurate results, we chose to implement the same muscle dynamics
simple four-layer MLP (300𝐾 parameters) using a variant of TD3 [Fu-               and physics algorithms as OpenSim [Sherman et al. 2011]; i.e., the
jimoto et al. 2018], a deterministic, off-policy, actor-critic RL algo-           articulated body algorithm following Featherstone [2007] and Jain
rithm. Specifically, we use FastTD3 [Seo et al. 2025], an optimized               [2011].
variant of TD3 which is tuned for parallel simulators through use                    Large-batch simulators designed for the GPU typically employ
of large batch sizes (8192 samples per update), large replay buffers              fixed-time step integrators since equal work per environment maps
(26,214,400 samples stored entirely on the GPU), and lower update-                well to GPU execution. However, muscles with high isometric forces
to-data ratios (8 updates per 4096 environment steps).                            and force-based constraints (e.g., Hunt-Crossley contacts) can lead to
   We used FastTD3 without notable algorithmic modifications. We                  stiff systems. Since fixed-step integrators require small time steps to
found the default exploration noise schedule in FastTD3 to be suffi-              prevent numerical instability, we implement a variable-step integra-
cient for our tasks, which we attribute to the high diversity already             tor which adjusts the step size for each environment dynamically
provided through large batch sizes. We observed no substantial im-                based on error estimates. While this introduces execution diver-
provement from exploration strategies such as gSDE [Raffin et al.                 gence across parallel environments, we found that using a variable
2021] or structured exploration like DEP [Schumacher et al. 2023],                step integrator provided stability and improved overall aggregate
which resulted in shorter episode lengths during training (see sec-               simulation throughput by up to an order of magnitude compared
tion G).                                                                          to a fixed-step integrator configured for comparable accuracy (see
   When any environment is reset, the starting state is randomized                section D of supplemental). During moments with few contacts,
by adding uniform noise to joint angles and velocities of a default               such as the flight phase of a sprint, the adaptive integrator can take
pose. We ensure no initial foot-ground penetration by running for-                larger time steps (varying from 30 to 10,000 Hz during execution
ward kinematics and adjusting the root height.                                    for our given model and tasks).

                                                                              5

                                                                                                                   Hip Flexion Angle                         Hip Flexion Moment                              Ground Reaction Force
   When simulating our full-body model across a batch of 4𝐾 worlds                                100.0                                                500                                                 1.5




                                                                                                                                                                                  Forward (BW)
                                                                                                                                        Moment (Nm)
                                                                                Angle (deg)
in parallel, Bolt computes the forward dynamics operator at ≈1.6
                                                                                                       37.5                                              0                                                 0.0
million states a second. Combined with the adaptive integrator, our
simulator achieves an aggregate throughput of 1000× real-time; i.e.,                           −25.0                                                  −500                                       −1.5
one hour of wall-clock time corresponds to 41 days of simulated                                             150
                                                                                                                  Knee Flexion Angle
                                                                                                                                                       250
                                                                                                                                                          Knee Flexion Moment
                                                                                                                                                                                                           8.0




                                                                                                                                        Moment (Nm)




                                                                                                                                                                                           Vertical (BW)
experience, achieving performance competitive with MuJoCo Warp




                                                                                              Angle (deg)
while implementing the same biomechanically-validated models                                                 75                                         75                                                 4.0

and algorithms as OpenSim.
                                                                                                              0                                       −100                                                 0.0
                                                                                                                  Ankle Flexion Angle                    Ankle Flexion Moment
                                                                                                             40                                        100                                                 0.6
6     Evaluation




                                                                                                                                        Moment (Nm)




                                                                                                                                                                                  Lateral (BW)
                                                                                        Angle (deg)
We evaluate our system by inspecting the visual realism of gen-                                             −5                                        −200                                                 0.0
erated motion for all tasks, and when possible, via comparison to
                                                                                                       −50                    −500                    −0.6
measurements of elite-level athletic performance. For each of the                                         0% 25% 50% 75% 100%     0% 25% 50% 75% 100%     0% 25% 50% 75% 100%
presented motions, we train up to five seeds and report results from                                                                                            Gait Cycle (%)
the policy with highest returns. See section H for an evaluation of                                                                                    Simulated          Experimental Data

training seed sensitivity.
                                                                                Fig. 4. The joint kinematics (left column) and joint moments (middle col-
6.1    100m Dash                                                                umn) for three key joints angles: hip flexion (top), knee ankle (middle row),
We focus our evaluation on the 100m dash, since our model was                   and ankle angle (bottom row) shows close agreement between our simulated
initially designed for sprinting and because there is extensive ex-             character (red line; maximum speed of 12.5 ± 0.5 m/s) with the experimen-
perimental data available to compare simulation outputs against.                tal data (gray line; 9.65 ± 0.25m/s) from Haralabidis et al. [2021]. Ground
                                                                                reaction forces measured in bodyweight (BW) are shown in the right-most
6.1.1 Visual Realism. As shown in Fig. 3, we train control policies             column. For our simulated character, we average across several gait cycles
that yield a high-speed sprinting motion for a start-to-finish 100m             (we define a single cycle as the interval between successive touchdowns
dash. (Please see accompanying video to review the motion.) Overall,            of the same foot) and show 25th-75th percentiles in red fill. Note that the
                                                                                experimental data curves exhibit slight discontinuities; the original dataset
the motion exhibits a high degree of visual realism. The sprinter’s
                                                                                only provides half a gait cycle per leg, so left and right side data were con-
gait features leading knee extension at foot contact, toe striking,
                                                                                catenated to approximate a full cycle.
and counter-rotation arm swing that is typical of athletic sprinting.
We do observe slightly less knee flexion, more frontal-plane motion,
and more excessive arm swing than that exhibited by elite sprinters.
Identifying the source of these differences–e.g., deficiencies in the              Finally, the simulated joint moments (center) resemble the ex-
musculoskeletal model vs. optimization failure remains future work.             perimental data, which reflect how the simulated muscles generate
                                                                                force at similar timings to a real sprinter. Peak ankle plantarflexion
6.1.2 Biomechanical Accuracy. We also compare our 100m dash                     moments are larger in the simulation, but this is expected based
motions with biomechanical measurements of elite-level sprinters.               on the higher sprinting speed compared to the experimental data.
   Kinematics and dynamics. We compare our simulated motion to                  While the hip flexion kinematics show close match, the peak hip
laboratory measurements of joint motion and ground reaction forces              flexion moment is lower than experimental values possibly due
taken from a international-competition caliber sprinter [Haralabidis            to subtle differences in muscle strengths or muscle coordination
et al. 2021]. Joint moments were computed using inverse dynamics,               between the sprinter model and the experimental participant.
with the kinematics and ground reaction forces as input.                           Activations. We also compare simulated muscle activations against
   Fig. 4 compares simulation with experimental data for hip, knee,             EMG timing data gathered from several athletic sprinters presented
and ankle flexion angles for one gait cycle of a sprint (these joints are       in Howard et al. [2018]. As shown in Fig. 5, the simulated activations
major lower-limb contributors to sprinting). There is a good match              align well with the measurement for several lower-body muscles
between the simulated and measured kinematics of the hip and knee               critical for sprinting, demonstrating that our policies predict realis-
joints (left column). Simulated ankle kinematics also match in overall          tic timings of when to activate muscles. One notable exception is
shape of the motion, though our simulations exhibit slightly higher             the vastus lateralis exhibiting minimal activation during the stance
ankle flexion during swing when the foot has left the ground. Our               of the simulated stride. We also note that this comparison is limited
simulation’s ground reaction forces (right column) also closely re-             to binary timing rather than EMG amplitude profiles, so it does not
semble measured data, although the magnitude of simulated ground                validate the magnitude of muscle activation.
reaction forces is about 2 bodyweights (BW) higher than those of
the measured data. Since the simulated sprinter reached higher peak                Race Statistics. Finally, we compare our simulated sprinter’s race-
velocity (12.5 ± 0.5 m/s) than the athlete measured in the experi-              level statistics to those of sprinters participating in the 2009 men’s
mental data (9.65 ± 0.25 m/s), a larger vertical ground reaction force          100m World Championship [Krzysztof and Mero 2013]. As shown
is expected. This discrepancy may also be due to the missing stance-            in Fig. 6, the simulated character finishes the 100m in around 10
phase knee flexion, which could help reduce impact and lower the                seconds, demonstrating the controller’s capacity for high-speed
peak vertical force.                                                            locomotion, though muscle fatigue is not modeled. The character

                                                                            6

                                          Hamstring                                                Rectus Femoris                                 Vastus Lateralis
                   100%                                                                                                                                                              While many aspects of the generated motions are realistic, there
                                                                                                                                                                                  are instances of unnatural-looking or unathletic motion. For exam-
                        50%                                                                                                                                                       ple, in the hurdles task, the character stutter-steps prior to a hurdle,
Muscle Activation (%)




                                                                                                                                                                                  lands with the trailing leg, and makes unnecessarily high jumps to
                         0%                                                                                                                                                       clear the hurdle. Due to this poor technique it finishes in approx-
                                       Gluteus Maximus                                             Gastrocnemius                                        Soleus
                   100%                                                                                                                                                           imately 15.0 seconds, notably slower than the 110m world record
                                                                                                                                                                                  of 12.8 seconds. The simulated sprinter’s poor technique may stem
                        50%                                                                                                                                                       from model’s weakness in the hip adductors or failure to optimize
                                                                                                                                                                                  out of a local minimum. For the backpedal and carioca tasks, we
                         0%
                                  0%   25%        50%   75%     100% 0%                            25%    50%   75%    100% 0%                    25%    50%     75%   100%
                                                                                                                                                                                  observe that upper body movement exhibits lower realism than the
                                                                                                     Gait Cycle (%)                                                               lower body, likely due to two reasons. First, the upper-model body
                                                                                              Simulated         Experimental Data                                                 has not had the same level of rigorous calibration as the lower body.
                                                                                                                                                                                  Second, arm movement provides significantly lower biomechanical
Fig. 5. Activations of major contributing muscles for our simulated character                                                                                                     benefit to the goal of faster locomotion, limiting the the optimizer’s
(averaged over several gait cycles; denoted by the red line with shaded                                                                                                           incentive to engage the arms in a purposeful manner.
25th–75th percentile band) closely align with periods of high EMG activity
recorded in human subjects (gray regions with error bars indicating one                                                                                                           6.3   Predictive Simulation: Effects of Tight Hamstrings
standard deviation) reported in Howard et al. [2018].
                                                                                                                                                                                  Since our system does not rely on kinematic demonstrations to
                                                                                                                                                                                  generate biomechanically realistic motion, it is possible to generate
                        4.0                                                             5.0                                            10.0
                                                                                                                                                                                  novel gaits by modifying aspects of our musculoskeletal model.
                                                                Stride Frequency (Hz)




                                                                                                                                                                                  One potential application is in understanding the effects of muscle
Stride Length (m)




                                                                                                                                                                                  tightness; for example, hamstring muscle tightness may influence
                                                                                                                            Time (s)




                        2.0                                                             2.5                                             5.0                                       sprint performance [Doyle et al. 2025; Pinillos et al. 2015] and the
                                                                                                                                                                                  muscles are a common site of injury [Maniar et al. 2023]. Flexibility,
                                                                                                                                                                                  however, is difficult to measure and there are few gold-standard
                        0.0                                                             0.0                                             0.0                                       controlled intervention studies that connect hamstrings flexibility to
                              0              50           100                                 0           50          100                     0            50          100
                                                                                                    Distance (m)                                                                  speed or injury risk. With our simulation framework, we can mimic
                                              Simulated                                   Bolt Berlin 2009              Rest of Finalists Berlin 2009
                                                                                                                                                                                  tight hamstrings through model modifications: we increase the ratio
                                                                                                                                                                                  of fiber to tendon length and modify the passive force-length curve
                                                                                                                                                                                  𝑓 𝑃𝐸 (such that the force increases more rapidly at shorter muscle
Fig. 6. Key metrics of the 100m dash: stride lengths (left), stride frequency                                                                                                     lengths) of the three main biarticular hamstrings muscles.
(middle), and splits (right) as a function of distance of our simulated char-
                                                                                                                                                                                     As expected, for both moderately and much tighter hamstrings,
acter (red line) demonstrate strong similarity to those of Usain Bolt (green
lines) and World Championship finalist sprinters (gray line) calculated in
                                                                                                                                                                                  hip flexion and knee extension are reduced, and as a consequence
Krzysztof and Mero [2013].                                                                                                                                                        stride lengths are shorter, and for the more severe condition, the
                                                                                                                                                                                  sprint is markedly slower (Fig. 8). This demonstrates promise to-
                                                                                                                                                                                  wards future frameworks for studying the relationships between
                                                                                                                                                                                  hamstring flexibility and performance.
chooses slightly longer yet slower strides, which may be attrib-
uted to either stronger, slower-activating muscles or more flexible                                                                                                               6.4   What is Necessary for Realistic Biomechanical
hamstrings (see section 6.3).                                                                                                                                                           Simulation?
                                                                                                                                                                                  Although we are not first to attempt muscle-driven simulation with-
6.2                               Additional Locomotion Tasks                                                                                                                     out the aid of demonstrations, our results achieve a substantially
In addition to the 100m dash, we also trained policies for all athletic                                                                                                           higher degree of realism than recent alternatives. To better under-
locomotion tasks in Table 1 (see Fig. 7). Each task features a unique                                                                                                             stand what aspects of our simulation were most essential, we assess
footwork pattern (running hurdles, hopping on one leg at speed,                                                                                                                   the effects of ablating the passive force tuning, elastic tendon, and
performing drills like carioca), and in all cases our system was able                                                                                                             variable pennation angles of the musculoskeletal model (see sec-
to generate high-speed locomotion with realistic looking footwork.                                                                                                                tion 3). Additionally, we show the effecting of replacing Bolt’s
We refer the reader to the supplemental video.                                                                                                                                    force-based contact and joint limits with the solver-based constraint
   The motions exhibit many qualities of visually realistic motion.                                                                                                               model of MuJoCo [Todorov et al. 2012].
For example, in the one-legged hop task, without explicitly reward-
ing for swinging its arms, the character learns to perform a counter-                                                                                                                Without tuning passive forces, the model exhibits excessive hip ro-
movement arm swing, which increases the maximum force applied                                                                                                                     tations. As described in Section 3, without tuning passive forces,
to the ground. In the uphill sprint, our simulated character leans                                                                                                                several muscles exhibited unrealistically high passive forces even
slightly forward, exhibits a wider stance, and keeps a flexed knee                                                                                                                within realistic ranges of motion (i.e., without joint hyperextension).
(which allows for more push-off force up the slope).                                                                                                                              As shown in Fig. 9, this often manifested as excessive hip rotation

                                                                                                                                                                              7

  Hurdles
  Running the Bend
  One-Legged Hop
  Backpedal
  Uphill Sprint
  Carioca




Fig. 7. Using the same reward function, but only varying the episode termination conditions, our system trains control policies for performing a range of
high-speed locomotion tasks. From top to bottom: hurdles, run along the curve of a track, one-legged hop, backpedal, uphill sprint, carioca.




                                                                            8

                     3.0                                                   5.0                                      7.0                                                    Stride Length                   Stride Frequency               Lateral Oscillation
                                                                                                                                                                  1:2                              1:0                              4.0




                                                   Stride Frequency (Hz)
 Stride Length (m)




                                                                                                                                            Probability Density
                                                                                                         Time (s)
                     1.5                                                   2.5                                      3.5
                                                                                                                                                                  0:6                              0:5                              2.0




                     0.0                                                   0.0                                      0.0
                                                                                                                                                                  0:0                             0:0                             0.0
                           0   25             50                                 0       25         50                    0   25   50
                                                                                     Distance (m)                                                                    0:0           1:5         3:0 0                 5         10     0:7        0:0          0:7
                                                                                                                                                                           Stride Length (m)              Stride Frequency (Hz) Lateral Foot Position at Contact (m)
                                    Control                                  10% Shorter Tendon               20% Shorter Tendon                                                         Control         Rigid Tendon    Zero Pennation     MuJoCo




Fig. 8. Our simulator demonstrates adaptation to sprinting in response to                                                                   Fig. 10. For the 100m dash, we study the effects of modeling choices on
tightened hamstrings muscles (control red, mild blue, severe orange) and                                                                    the resulting motion. Ignoring tendon compliance (blue) results in greater
predicts that increasing the hamstring tightness results in shorter stride                                                                  variance in stride frequency (middle), while fixing pennation angles (orange)
lengths (left), more frequent strides (middle), and an overall slower sprint                                                                does not have a significant impact on the resulting stride length (left), stride
(right).                                                                                                                                    frequency (middle), and lateral position of each step (right) when compared
                                                                                                                                            to our control (red). The solver-based constraints (green), however, led to
                                                                                                                                            shorter strides and significantly more variance in the stride frequency and
                                                                                                                                            lateral position of each foot contact. Results are averaged over five seeds
                                                                                                                                            and several gait cycles.
Original




                                                                                                                                            it is crucial to model tendon elasticity when estimating metabolic
                                                                                                                                            cost in endurance running [Uchida et al. 2016].

                                                                                                                                               Realistic sprinting gaits do not emerge after replacing force-based
                                                                                                                                            constraints with the MuJoCo constraint solver. We found that when
                                                                                                                                            using the MuJoCo constraint solver, the simulated sprinters exhib-
Calibrated




                                                                                                                                            ited unstable gaits characterized by excessive lateral foot motion
                                                                                                                                            and greater variance in stride frequency and length. This is similar
                                                                                                                                            to the findings in Schumacher et al. [2025], where biomechanically
                                                                                                                                            accurate muscle and contact simulation was also essential for pro-
                                                                                                                                            ducing natural-looking predictive simulation. However, inspection
                                                                                                                                            of the contact forces and joint moments (see section J) did not reveal
                                                                                                                                            substantial differences between the force-based and solver-based
Fig. 9. Calibrating the muscle passive force parameters (bottom) prevents                                                                   constraints. We speculate degradation in gait quality may be due
the excessive hip rotation typically found when using the original parame-
                                                                                                                                            to the solver handling the joint limits in a manner that is too stiff
ters (top) from occurring. Half a gait cycle is shown from left to right.
                                                                                                                                            (recall constraint forces are directly used in our reward function as
                                                                                                                                            the 𝑟 pain ). While tuning solver parameters can yield softer limits,
                                                                                                                                            achieving a stable calibration proved difficult and often resulted in
(see section C for a kinematic comparison). Policy optimization fre-                                                                        motions that significantly violated joint limits. We suggest future
quently exploited this artifact, leveraging the model’s large passive                                                                       work that explores how constraint-solver differences can lead to
forces to correct hip rotations rather than learning a potentially                                                                          significant overall gait changes.
slower muscle coordination strategy.

   For the 100m dash, ignoring variable pennation angles does not                                                                           7                      Discussion and Limitations
seem to affect gait, while using rigid tendons may affect stride fre-                                                                       We have demonstrated that by combining well-calibrated biome-
quency. We observed no discernible visual differences (compared to                                                                          chanical models, high-performance simulation, and modern DRL
the control) when ignoring pennation angles; and only found slight                                                                          optimization techniques, it is possible to produce results that chal-
differences in key sprinting metrics (Fig. 10). Given that a fixed                                                                          lenge the widely-held assumption that demonstrations are necessary
zero pennation angle increases effective muscle strength, this result                                                                       for DRL to generate visually realistic human motion. We will release
is less surprising for a maximum performance task like sprinting.                                                                           our full-body musculoskeletal sprinter model and GPU-accelerated
However, using rigid tendons may increase the variance in stride                                                                            simulation framework open source. We hope this infrastructure
frequency. This may be a result of the additional effort required from                                                                      will accelerate new research and techniques in computer anima-
the muscle fiber in the absence of the tendon’s ability to store and                                                                        tion, biomechanics, medicine, and sports science (e.g., studies of
return energy during gait. We caution that these findings only stem                                                                         maximizing athletic performance and injury prevention).
from study of the 100m dash. Accurate elastic tendons may be nec-                                                                              To continue to improve motion quality and to scale to a wider
essary for other athletic tasks. For example, prior work has shown                                                                          scope of athletic activities, limitations in our musculoskeletal model

                                                                                                                                        9

need to be addressed. While the biomechanics community has histor-                           Friedl De Groote, Allison L Kinney, Anil V Rao, and Benjamin J Fregly. 2016. Evaluation
ically emphasized lower-body mechanics, extending our calibration                                of direct collocation optimal control problem formulations for solving the muscle
                                                                                                 redundancy problem. Ann. Biomed. Eng. 44, 10 (Oct. 2016), 2922–2936.
and adding degrees of freedom to the upper body will be essen-                               Kevin Doyle, Corry Brinken, Christina Capito, Emily Karp, Marisa Mariani, Sara Meza,
tial for tasks that demand complex, full-body coordination, such as                              and Jason Grimes. 2025. The Impact of Vertical Jump Height, Hamstrings Flexibility
                                                                                                 and Strength on Maximal Sprint Speed in Division I Track and Field Athletes.
throwing a ball or swinging a tennis racket. Furthermore, muscle fa-                             Journal of strength and conditioning research (06 2025). https://doi.org/10.1519/JSC.
tigue was not modeled, meaning the simulated sprinter maintained                                 0000000000005175
maximal output throughout the race and did not exhibit the tech-                             R. Featherstone. 2007. Rigid Body Dynamics Algorithms. Springer US. https://books.
                                                                                                 google.com/books?id=fTbcsgEACAAJ
nique changes (decreased stride rate, altered coordination) observed                         Yusen Feng, Xiyan Xu, and Libin Liu. 2023. MuscleVAE: Model-Based Controllers of
in real athletes. It should also be acknowledged that muscle capac-                              Muscle-Actuated Characters. In SIGGRAPH Asia 2023 Conference Papers (Sydney,
ity cannot be directly verified against elite sprinters; only indirect                           NSW, Australia) (SA ’23). Association for Computing Machinery, New York, NY,
                                                                                                 USA, Article 3, 11 pages. https://doi.org/10.1145/3610548.3618137
estimates, such as MRI-based cross-sectional area, are possible, and                         Scott Fujimoto, Herke van Hoof, and David Meger. 2018. Addressing Function Approxi-
biomechanical models are typically validated only through inverse                                mation Error in Actor-Critic Methods. CoRR abs/1802.09477 (2018). arXiv:1802.09477
                                                                                                 http://arxiv.org/abs/1802.09477
or tracking simulations. In general, we believe there are significant                        Thomas Geijtenbeek. 2021. The Hyfydy Simulation Software. https://hyfydy.com
future opportunities for exploring how to automate and optimize                              Thomas Geijtenbeek, Michiel van de Panne, and A. Frank van der Stappen. 2013. Flexible
model calibration processes.                                                                     muscle-based locomotion for bipedal creatures. ACM Trans. Graph. 32, 6, Article
                                                                                                 206 (Nov. 2013), 11 pages. https://doi.org/10.1145/2508363.2508399
   Additionally, our results are limited to maximum effort tasks                             Tuomas Haarnoja, Aurick Zhou, Pieter Abbeel, and Sergey Levine. 2018. Soft Actor-
where control policies can be guided by dense progress rewards. This                             Critic: Off-Policy Maximum Entropy Deep Reinforcement Learning with a Stochastic
is not be true for more complex athletic tasks than locomotion (e.g,                            Actor. arXiv:1801.01290 [cs.LG] https://arxiv.org/abs/1801.01290
                                                                                             Samuel R Hamner, Ajay Seth, and Scott L Delp. 2010. Muscle contributions to propulsion
high jump, shot put, gymnastics), which will require optimization                                and support during running. J. Biomech. 43, 14 (Oct. 2010), 2709–2716.
within sparse reward landscapes. We believe our methods and in-                              Nicos Haralabidis, Ashton J Eaton, Scott L Delp, and Jennifer L Hicks. 2025. Simulations
                                                                                                 reveal how touchdown kinematic variables affect top sprinting speed: Implications
frastructure provide a good starting point for the study of advanced                             for coaching. Med. Sci. Sports Exerc. 57, 12 (Dec. 2025), 2807–2815.
control policies for high-dimensional musculoskeletal models. Over-                          Nicos Haralabidis, Gil Serrancolí, Steffi Colyer, Ian Bezodis, Aki Salo, and Dario Cazzola.
all our vision is to create a system for simulating and controlling a                            2021. Three-dimensional data-tracking simulations of sprinting using a direct
                                                                                                 collocation optimal control approach. PeerJ 9, e10975 (March 2021), e10975.
digital athlete that can perform a wide range of Olympic events at                           Kaibo He, Chenhui Zuo, Chengtian Ma, and Yanan Sui. 2024. DynSyn: dynamical syn-
the level of top international athletes.                                                         ergistic representation for efficient learning and control in overactuated embodied
                                                                                                 systems. In Proceedings of the 41st International Conference on Machine Learning
                                                                                                (Vienna, Austria) (ICML’24). JMLR.org, Article 727, 18 pages.
Acknowledgments                                                                              Jennifer L Hicks, Thomas K Uchida, Ajay Seth, Apoorva Rajagopal, and Scott L Delp.
                                                                                                 2015. Is my model good enough? Best practices for verification and validation of
Support for this project was provided by the Stanford Wu Tsai                                    musculoskeletal models and simulations of movement. J. Biomech. Eng. 137, 2 (Feb.
Human Performance Alliance and by Mobilize Center which is sup-                                  2015), 020905.
ported by the National Institutes of Health via grant P41EB027060.                           Archibald Vivian Hill. 1938.             The heat of shortening and the dynamic
                                                                                                 constants of muscle.            Proceedings of the Royal Society of London. B.
We would like to thank Younggyo Seo for valuable conversations.                                  Biological Sciences 126, 843 (10 1938), 136–195.                     https://doi.org/10.
                                                                                                1098/rspb.1938.0050             arXiv:https://royalsocietypublishing.org/rspb/article-
References                                                                                       pdf/126/843/136/153059/rspb.1938.0050.pdf
                                                                                             Jessica K. Hodgins, Wayne L. Wooten, David C. Brogan, and James F. O’Brien. 1995.
Farzad Abdolhosseini, Hung Yu Ling, Zhaoming Xie, Xue Bin Peng, and Michiel van de              Animating Human Athletics. In Proceedings of ACM SIGGRAPH 95 (Los Angeles,
   Panne. 2019. On Learning Symmetric Locomotion. In Motion, Interaction and Games               CA). ACM Press, 71–78. https://doi.org/10.1145/218380.218414
   (Newcastle upon Tyne, United Kingdom) (MIG ’19). Association for Computing                Róisín M Howard, Richard Conway, and Andrew J Harrison. 2018. Muscle activity in
   Machinery, New York, NY, USA, Article 19, 10 pages. https://doi.org/10.1145/                  sprinting: a review. Sports Biomech. 17, 1 (March 2018), 1–17.
   3359566.3360070                                                                           K. H. Hunt and F. R. E. Crossley. 1975. Coefficient of Restitution Interpreted as Damping
David C Ackland, Ponnaren Pak, Martin Richardson, and Marcus G Pandy. 2008. Mo-                  in Vibroimpact. Journal of Applied Mechanics 42, 2 (June 1975), 440–445. https:
   ment arms of the muscles crossing the anatomical shoulder. J. Anat. 213, 4 (Oct.             //doi.org/10.1115/1.3423596
   2008), 383–390.                                                                           Abhinandan Jain. 2011. Single Rigid Body Dynamics. Springer US, Boston, MA. https:
Amazon FAR, Pieter Abbeel, Juyue Chen, Rocky Duan, Alejandro Escontrela, Manan                  //doi.org/10.1007/978-1-4419-7267-5_2
   Gandhi, Samuel Gundry, Xiaoyu Huang, Angjoo Kanazawa, Tomasz Lewicki, Jiaman              Yifeng Jiang, Tom Van Wouwe, Friedl De Groote, and C. Karen Liu. 2019. Synthesis of
   Li, Karen Liu, Clay Rosenthal, Younggyo Seo, Carlo Sferrazza, Guanya Shi, Linda               biologically realistic human motion using joint torque actuation. ACM Trans. Graph.
   Shih, Jonathan Tseng, Zhen Wu, Lujie Yang, Brent Yi, and Yuanhang Zhang. 2026.                38, 4, Article 72 (July 2019), 12 pages. https://doi.org/10.1145/3306346.3322966
   Holosoma. https://github.com/amazon-far/holosoma                                          Marilyn Keller, Keenon Werling, Soyong Shin, Scott Delp, Sergi Pujades, C. Karen
Cameron Berg, Vittorio Caggiano, and Vikash Kumar. 2024. SAR: Generalization of Phys-            Liu, and Michael J. Black. 2023. From Skin to Skeleton: Towards Biomechanically
   iological Agility and Dexterity via Synergistic Action Representation. Autonomous            Accurate 3D Digital Humans. ACM Trans. Graph. 42, 6, Article 253 (Dec. 2023),
   Robots 48, 8 (14 Nov 2024), 28. https://doi.org/10.1007/s10514-024-10182-4                   12 pages. https://doi.org/10.1145/3618381
Athanassios Bissas, Josh Walker, Giorgos P. Paradisis, Brian Hanley, Catherine B.            Adam Kewley, Julia van Beesel, and Ajay Seth. 2026. OpenSim Creator: An Interactive
   Tucker, Nils Jongerius, Aaron Thomas, Stéphane Merlino, Pierre-Jean Vazel,                    User Interface for Building OpenSim Musculoskeletal Models. Journal of Open
   and Olivier Girard. 2022. Asymmetry in sprinting: An insight into sub-10                      Source Software 11, 117 (2026), 8284. https://doi.org/10.21105/joss.08284
   and sub-11 s men and women sprinters. Scandinavian Journal of Medicine                    Minkwan Kim and Yoonsang Lee. 2025. FreeMusco: Motion-Free Learning of Latent
   & Science in Sports 32, 1 (2022), 69–82.         https://doi.org/10.1111/sms.14068            Control for Morphology-Adaptive Locomotion in Musculoskeletal Characters. In
   arXiv:https://onlinelibrary.wiley.com/doi/pdf/10.1111/sms.14068                               Proceedings of the SIGGRAPH Asia 2025 Conference Papers (SA Conference Papers ’25).
Elsa K. Bunz, Daniel F. B. Haeufle, Syn Schmitt, and Thomas Geijtenbeek. 2025. A                Association for Computing Machinery, New York, NY, USA, Article 38, 11 pages.
   spinal network of proprioceptive reflexes can produce a variety of bipedal gaits.             https://doi.org/10.1145/3757377.3764002
   Communications Biology 9, 1 (16 Dec 2025), 36. https://doi.org/10.1038/s42003-025-        Maćkała Krzysztof and Antti Mero. 2013. A kinematics analysis of three best 100 m
   09307-x                                                                                       performances ever. J. Hum. Kinet. 36, 1 (March 2013), 149–160.
Alberto Silvio Chiappa, Alessandro Marin Vargas, Ann Zixiang Huang, and Alexander            Seunghwan Lee, Yifeng Jiang, and C. Karen Liu. 2023. Anatomically Detailed Simulation
   Mathis. 2023. Latent Exploration for Reinforcement Learning. In Proceedings of                of Human Torso. ACM Trans. Graph. 42, 4, Article 40 (July 2023), 11 pages. https:
   the 37th International Conference on Neural Information Processing Systems (New              //doi.org/10.1145/3592425
   Orleans, LA, USA) (NIPS ’23). Curran Associates Inc., Red Hook, NY, USA, Article
   2466, 23 pages.


                                                                                        10

Seunghwan Lee, Moonseok Park, Kyoungmin Lee, and Jehee Lee. 2019. Scalable muscle-                 Michael A Sherman, Ajay Seth, and Scott L Delp. 2011. Simbody: multibody dynamics
   actuated human simulation and control. ACM Trans. Graph. 38, 4, Article 73 (July                   for biomedical research. Procedia IUTAM 2 (2011), 241–261.
   2019), 13 pages. https://doi.org/10.1145/3306346.3322972                                        Shinjiro Sueda, Andrew Kaufman, and Dinesh K. Pai. 2008. Musculotendon simulation
Sung-Hee Lee, Eftychios Sifakis, and Demetri Terzopoulos. 2009. Comprehensive                         for hand animation. ACM Trans. Graph. 27, 3 (Aug. 2008), 1–8. https://doi.org/10.
   biomechanical modeling and simulation of the upper body. ACM Trans. Graph. 28,                     1145/1360612.1360682
   4, Article 99 (Sept. 2009), 17 pages. https://doi.org/10.1145/1559755.1559756                   Chen Tessler, Yunrong Guo, Ofir Nabati, Gal Chechik, and Xue Bin Peng. 2024. Masked-
Yoonsang Lee, Moon Seok Park, Taesoo Kwon, and Jehee Lee. 2014. Locomotion control                    Mimic: Unified Physics-Based Character Control Through Masked Motion Inpaint-
   for many-muscle humanoids. ACM Trans. Graph. 33, 6, Article 218 (Nov. 2014),                       ing. ACM Transactions on Graphics (TOG) (2024).
   11 pages. https://doi.org/10.1145/2661229.2661233                                               Guy Tevet, Sigal Raab, Setareh Cohan, Daniele Reda, Zhengyi Luo, Xue Bin Peng,
Hung Yu Ling, Fabio Zinno, George Cheng, and Michiel Van De Panne. 2020. Character                    Amit Haim Bermano, and Michiel van de Panne. 2025. CLoSD: Closing the Loop
   controllers using motion vaes. ACM Transactions on Graphics (TOG) 39, 4 (2020),                    between Simulation and Diffusion for multi-task character control. In The Thirteenth
   40–1.                                                                                              International Conference on Learning Representations. https://openreview.net/forum?
Zhengyi Luo, Jinkun Cao, Sammy Christen, Alexander Winkler, Kris Kitani, and                          id=pZISppZSTv
   Weipeng Xu. 2024a. Omnigrasp: Grasping diverse objects with simulated humanoids.                Andrea Tirinzoni, Ahmed Touati, Jesse Farebrother, Mateusz Guzek, Anssi Kanervisto,
   Advances in Neural Information Processing Systems 37 (2024), 2161–2184.                            Yingchen Xu, Alessandro Lazaric, and Matteo Pirotta. 2025. Zero-shot Whole-Body
Zhengyi Luo, Jinkun Cao, Kris Kitani, Weipeng Xu, et al. 2023. Perpetual humanoid                     Humanoid Control via Behavioral Foundation Models. (2025).
   control for real-time simulated avatars. In Proceedings of the IEEE/CVF International           Emanuel Todorov, Tom Erez, and Yuval Tassa. 2012. MuJoCo: A physics engine for
   Conference on Computer Vision. 10895–10904.                                                        model-based control. In 2012 IEEE/RSJ International Conference on Intelligent Robots
Zhengyi Luo, Jinkun Cao, Josh Merel, Alexander Winkler, Jing Huang, Kris Kitani,                      and Systems. IEEE, 5026–5033. https://doi.org/10.1109/IROS.2012.6386109
   and Weipeng Xu. 2024b. Universal humanoid motion representations for physics-                   T.K. Uchida, S.L. Delp, and D. Delp. 2021. Biomechanics of Movement: The Science of
   based control. In International Conference on Learning Representations, Vol. 2024.                 Sports, Robotics, and Rehabilitation. MIT Press. https://books.google.com/books?
   56766–56782.                                                                                       id=Hu8OEAAAQBAJ
Miles Macklin. 2022. Warp: A High-performance Python Framework for GPU Simula-                     Thomas K. Uchida, Jennifer L. Hicks, Christopher L. Dembia, and Scott L. Delp. 2016.
   tion and Graphics. https://github.com/NVIDIA/warp                                                  Stretching Your Energetic Budget: How Tendon Compliance Affects the Metabolic
Nirav Maniar, Declan Singleton Carmichael, Jack Thomas Hickey, Ryan Gregory Tim-                      Cost of Running. PLOS ONE 11, 3 (03 2016), 1–19. https://doi.org/10.1371/journal.
   mins, Argell Joseph San Jose, Jessica Dickson, and David Opar. 2023. Incidence and                 pone.0150378
   prevalence of hamstring injuries in field-based team sports: a systematic review and            Scott D. Uhlrich, Rachel W. Jackson, Ajay Seth, Julie A. Kolesar, and Scott L. Delp.
   meta-analysis of 5952 injuries from over 7 million exposure hours. British Journal of              2022. Muscle coordination retraining inspired by musculoskeletal simulations
   Sports Medicine 57, 2 (2023), 109–116. https://doi.org/10.1136/bjsports-2021-104936                reduces knee contact force. Scientific Reports 12, 1 (07 Jul 2022), 9842. https:
   arXiv:https://bjsm.bmj.com/content/57/2/109.full.pdf                                               //doi.org/10.1038/s41598-022-13386-9
Matthew Millard, Thomas Uchida, Ajay Seth, and Scott L Delp. 2013. Flexing computa-                Tom Van Wouwe, Jennifer Hicks, Scott Delp, and Karen C Liu. 2024. A simulation
   tional muscle: modeling and simulation of musculotendon dynamics. J. Biomech.                      framework to determine optimal strength training and musculoskeletal geometry
   Eng. 135, 2 (Feb. 2013), 021005.                                                                   for sprinting and distance running. PLoS Comput. Biol. 20, 2 (Feb. 2024), e1011410.
Yuxuan Mu, Ziyu Zhang, Yi Shi, Dun Yang, Minami Matsumoto, Kotaro Imamura, Guy                     Huawei Wang, Vittorio Caggiano, Guillaume Durandau, Massimo Sartori, and Vikash
   Tevet, Chuan Guo, Michael Taylor, Chang Shu, Pengcheng Xi, and Xue Bin Peng.                       Kumar. 2022a. MyoSim: Fast and physiologically realistic MuJoCo models for mus-
   2026. SMP: Reusable Score-Matching Motion Priors for Physics-Based Character                       culoskeletal and exoskeletal studies. In 2022 International Conference on Robotics and
   Control. ACM Transactions on Graphics (Proceedings of SIGGRAPH 2026) (2026).                       Automation (ICRA). 8104–8111. https://doi.org/10.1109/ICRA46639.2022.9811684
Carmichael F Ong, Thomas Geijtenbeek, Jennifer L Hicks, and Scott L Delp. 2019. Pre-               Huawei Wang, Vittorio Caggiano, Guillaume Durandau, Massimo Sartori, and Vikash
   dicting gait adaptations due to ankle plantarflexor muscle weakness and contracture                Kumar. 2022b. MyoSim: Fast and physiologically realistic MuJoCo models for mus-
   using physics-based musculoskeletal simulations. PLoS Comput. Biol. 15, 10 (Oct.                   culoskeletal and exoskeletal studies. In 2022 International Conference on Robotics and
   2019), e1006993.                                                                                   Automation (ICRA). 8104–8111. https://doi.org/10.1109/ICRA46639.2022.9811684
Xue Bin Peng, Pieter Abbeel, Sergey Levine, and Michiel van de Panne. 2018. DeepMimic:             Jack M. Wang, Samuel R. Hamner, Scott L. Delp, and Vladlen Koltun. 2012. Optimizing
   example-guided deep reinforcement learning of physics-based character skills. ACM                  locomotion controllers using biologically-based actuators and objectives. ACM
   Trans. Graph. 37, 4, Article 143 (July 2018), 14 pages. https://doi.org/10.1145/3197517.           Trans. Graph. 31, 4, Article 25 (July 2012), 11 pages. https://doi.org/10.1145/2185520.
   3201311                                                                                            2185521
Xue Bin Peng, Yunrong Guo, Lina Halper, Sergey Levine, and Sanja Fidler. 2022. ASE:                Yunyue Wei, Chenhui Zuo, and Yanan Sui. 2026. Scalable Exploration for High-
   Large-scale Reusable Adversarial Skill Embeddings for Physically Simulated Char-                   Dimensional Continuous Control via Value-Guided Flow. arXiv:2601.19707 [cs.LG]
   acters. ACM Trans. Graph. 41, 4, Article 94 (July 2022).                                           https://arxiv.org/abs/2601.19707
Xue Bin Peng, Ze Ma, Pieter Abbeel, Sergey Levine, and Angjoo Kanazawa. 2021. AMP:                 Pei Xu, Yufei Ye, Shuchun Sun, Yu Ding, Elizabeth Schumann, and C. Karen Liu. 2026.
   Adversarial Motion Priors for Stylized Physics-Based Character Control. CoRR                       MUSIC: Learning Muscle-Driven Dexterous Hand Control. arXiv:2604.23886 [cs.GR]
   abs/2104.02180 (2021). arXiv:2104.02180 https://arxiv.org/abs/2104.02180                           https://arxiv.org/abs/2604.23886
Felipe Pinillos, Alberto Ruiz-Ariza, Rafael Del Castillo, and Pedro Latorre Román.                 KangKang Yin, Kevin Loken, and Michiel van de Panne. 2007. SIMBICON: simple
   2015. Impact of limited hamstring flexibility on vertical jump, kicking speed, sprint,             biped locomotion control. ACM Trans. Graph. 26, 3 (July 2007), 105–es. https:
   and agility in young football players. Journal of sports sciences (03 2015), 1–5.                  //doi.org/10.1145/1276377.1276509
   https://doi.org/10.1080/02640414.2015.1022577                                                   Wenhao Yu, Greg Turk, and C. Karen Liu. 2018. Learning symmetric and low-energy
Antonin Raffin, Jens Kober, and Freek Stulp. 2021. Smooth Exploration for Robotic                     locomotion. ACM Trans. Graph. 37, 4, Article 144 (July 2018), 12 pages. https:
   Reinforcement Learning. arXiv:2005.05719 [cs.LG] https://arxiv.org/abs/2005.05719                  //doi.org/10.1145/3197517.3201397
John Schulman, Filip Wolski, Prafulla Dhariwal, Alec Radford, and Oleg Klimov.                     Ziyu Zhang, Sergey Bashkirov, Dun Yang, Yi Shi, Michael Taylor, and Xue Bin Peng.
   2017. Proximal Policy Optimization Algorithms. CoRR abs/1707.06347 (2017).                         2025. Physics-Based Motion Imitation with Adversarial Differential Discriminators.
   arXiv:1707.06347 http://arxiv.org/abs/1707.06347                                                   In SIGGRAPH Asia 2025 Conference Papers (SIGGRAPH Asia ’25 Conference Papers).
Pierre Schumacher, Thomas Geijtenbeek, Vittorio Caggiano, Vikash Kumar, Syn Schmitt,               Chenhui Zuo, Kaibo He, Jing Shao, and Yanan Sui. 2024. Self Model for Embodied Intel-
   Georg Martius, and Daniel F.B. Haeufle. 2025. Emergence of natural and robust                      ligence: Modeling Full-Body Human Musculoskeletal System and Locomotion Con-
   bipedal walking by learning from biologically plausible objectives. iScience 28, 4                 trol with Hierarchical Low-Dimensional Representation. arXiv:2312.05473 [cs.AI]
   (2025), 112203. https://doi.org/10.1016/j.isci.2025.112203                                         https://arxiv.org/abs/2312.05473
Pierre Schumacher, Daniel Haeufle, Dieter Büchler, Syn Schmitt, and Georg Martius.
   2023. DEP-RL: Embodied Exploration for Reinforcement Learning in Overactuated
   and Musculoskeletal Systems. In The Eleventh International Conference on Learning
   Representations. https://openreview.net/forum?id=C-xa_D3oTj6
Younggyo Seo, Carmelo Sferrazza, Haoran Geng, Michal Nauman, Zhao-Heng Yin, and
   Pieter Abbeel. 2025. FastTD3: Simple, Fast, and Capable Reinforcement Learning
   for Humanoid Control. arXiv:2505.22642 [cs.RO] https://arxiv.org/abs/2505.22642
Ajay Seth, Meilin Dong, Ricardo Matias, and Scott Delp. 2019. Muscle Contributions
   to Upper-Extremity Movement and Work From a Musculoskeletal Model of the
   Human Shoulder. Frontiers in Neurorobotics Volume 13 - 2019 (2019). https://doi.
   org/10.3389/fnbot.2019.00090




                                                                                              11

1                            2                               3                                                                            Hip Flexion 15◦            Hip Flexion 45◦             Hip Flexion 75◦
                                                                                                                                   20                         20                          20




                                                                                                                     Original
                                                                                           Hip Passive Moment (Nm)
                                                                                                                                  −30                        −30                         −30


                                                                                                                                  −80                         −80                         −80
                                                                                                                                    −45          0          45 −45            0         45 −45          0           45

                                                                                                                                   20                         20                          20




                                                                                                                     Calibrated
                                                                                                                                  −30                        −30                         −30
4                            5                               6
                                                                                                                                  −80                         −80                         −80
                                                                                                                                    −45          0          45 −45            0         45 −45          0           45
                                                                                                                                                                   Hip Rotation (deg)
                                                                                                                                               Quad Fem            Gemellus        Other Muscles            Total



                                                                                          Fig. S2. Calibrating the muscle passive force parameters (bottom) reduces
                                                                                          the passive hip rotation moments seen with the original parameters (top),
                                                                                          particularly at higher hip flexion angles (from left to right: 15◦ , 45◦ , 75◦ ).
                                                                                          The total passive moment (black) is dominated by the quadratus femoris
Fig. S1. Although our model and reward functions were designed for loco-                  (blue) and gemellus (orange) muscles, with the contribution from remaining
motion tasks, our system is capable of producing realistic motions for as a               muscles shown in gray. Flattening the passive force-length curves of these
standing vertical jump, exhibiting a counter-movement arm swing at the                    two muscles greatly reduces the total passive moment at high hip rotation
start of the motion.                                                                      and flexion angles.


A    Supplemental Video                                                                   mimic the standing vertical task. Next, we zero out the jump reward
The accompanying video can be found at                                                    after one second in the episode (leaving only 𝑟 alive and 𝑟 pain ) so that
https://youtu.be/vy2horWAkM4                                                              the model only performs one jump and must land without falling.

B    Additional Task: Standing Vertical Jump                                              C                          Model Construction and Calibration: Additional Details
Our main text focuses on using the same reward function designed                             Lower Body. Compared to the generic model described by Ham-
for locomotion tasks and only varying episode termination condi-                          ner et al. [2010], the model from Haralabidis et al. [2025] doubles
tions. We demonstrate that our framework can generate motions                             the maximum isometric forces of the muscles to increase muscle
for additional movements, such as a standing vertical jump (Fig. S1).                     capacity and enable tracking of sprinting motions. However, this
The goal of the standing vertical jump is to reach the right hand                         may result in unrealistically “stiff” muscles with high passive forces.
as high as possible. Without explicitly rewarding the agent for arm                          Following Uhlrich et al. [2022], we tuned muscle passive forces
swing, the simulated character learns to generate a realistic counter-                    by sampling across a range of poses and modifying the width of the
movement with arm swing to increase the vertical push-off force.                          passive force length curves. For example, in Fig. S2 we found that at
The simulated character reaches a maximum height of around 2.85m,                         high values of both hip flexion and rotation, the quadratus femoris
slightly lower than the NBA rim height of 3.05m.                                          and gemelli muscles produce excessively large passive forces (up
   We found that our policy optimization was unable to find a good                        to 4× their isometric force). For these muscles, we increased the
solution when using only a sparse reward, in which the agent re-                          tendon slack length and modified the width of the passive fiber force-
ceives reward only at the end of the episode, equal to the maximum                        length curves, increasing the strain required to reach maximum
height reached during that episode. With a high dimensional action                        isometric passive forces. This passive force calibration eliminated
space, this becomes a challenging problem to optimize over, and                           the excessive hip rotation exhibited by the original model’s gait, as
likely requires more effective exploration.                                               shown in the visual comparison in Fig. 9 of the main text and in the
   We instead choose to start with the reward function used in the                        joint-kinematics comparison in Fig. S3.
Humenv repository [Tirinzoni et al. 2025] which provides a dense
reward which increases with higher height, more upright torso, and                           Upper Body. The upper body musculature is based on a published
higher upward velocity:                                                                   shoulder model with thoracoscapular muscles that produce realistic
                                                                                          shoulder motions and activity matching experimental EMG mea-
       𝑟 jump = 𝑟 jumping (ℎ head ) · 𝑟 upright (𝑞 torso ) · 𝑟 velocity (𝑣 com,𝑦 )        surements [Seth et al. 2019]. Since we do not model the degrees
where ℎ head is the height of the head and 𝑞 torso is the rotation of                     of freedom for the scapula, forearm pronation, or hand articula-
the torso. 𝑟 jumping , 𝑟 upright , and 𝑟 velocity are all defined as sigmoid              tion, we only include the major muscles that contribute to shoulder
functions that reach their maximum at specified values.                                   flexion/abduction/rotation and elbow flexion. Insertion points for
  For our reward, we ignore the 𝑟 upright term (as we do not want to                      retained muscles that originally attached to these removed degrees
provide the policy too much guidance on the desired motion) and                           of freedom are left unchanged, since the associated bodies (e.g.,
replace ℎ head with the height of the right hand ℎ hand, r in order to                    scapula) remain in the model but are welded in place.

                                                                                     12

                      Hip Flexion               Hip Adduction                Hip Rotation                                                                     Deltoid                                                                         Pectoralis Major
               90                        30                          45                                                               Ackland et al. (2008)                Deltoid ant.                                         Ackland et al. (2008)         Pect. major sup.




                                                                                                                                                                                            Shoulder Abduction (mm)
                                                                                                                                                                           Deltoid med.                                                                       Pect. major med.




                                                                                                    Shoulder Flexion (mm)
                                                                                                                                             Deltoid ant.                                                                            Pect. major sup.
                                                                                                                                             Deltoid med.                  Deltoid post.                                             Pect. major med.         Pect. major inf.
                                                                                                                             50              Deltoid post.
                                                                                                                                                                                                                       20            Pect. major inf.
Angle (deg)




               30                         0                           0
                                                                                                                              0                                                                                       −20


              −30                    −30                       −45                                                          −50
                 0%   25% 50% 75% 100% 0%       25% 50% 75% 100% 0%         25% 50% 75% 100%                                                                                                                          −60
                                                                                                                                  0                         60                        120                                   0                      60                        120
                                                Gait Cycle (%)                                                                                    Shoulder Flexion (deg)                                                                 Shoulder Abduction (deg)
                                    Calibrated Passive       Uncalibrated Passive

                                                                                                    Fig. S5. We validate our muscle geometry for several key upper body mus-
Fig. S3. Using the original characteristic curves for muscle passive forces                         cles, such as the deltoid (left) and pectoralis major muscles (right), by
presented in Haralabidis et al. [2025] (blue) resulted in excessive hip rotation                    demonstrating our computed muscle moment arms match the experimental
(right) during the swing phase of a sprint. After calibrating passive force                         findings reported in [Ackland et al. 2008] across a wide range of shoulder
curves (red), the excessive hip rotations vanish.                                                   extension and abduction angles.


                                                                                                    as the fraction of this band that 𝑞 has exceeded:
                                                                                                                         𝑞 − 𝑞 up
                                                                                                                                                                        
                                                                                                                                                          𝑞 low − 𝑞
                                                                                                           𝑡 up = clip            , 0, 1 , 𝑡 low = clip             , 0, 1
                                                                                                                           𝛿𝑡                                 𝛿𝑡
                                                                                                    and smoothly interpolate the applied stiffness using the smoothstep
                                                                                                    function 𝑤 (𝑡) = 3𝑡 2 − 2𝑡 3 , giving activation weights 𝑤 up = 𝑤 (𝑡 up )
                                                                                                    and 𝑤 low = 𝑤 (𝑡 low ). The resulting limit torque is then formulated
                                                                                                    as:
                                                                                                                             𝜏limit = −𝑤 up𝑘 (𝑞 − 𝑞 up ) + 𝑤 low𝑘 (𝑞 low − 𝑞) − 𝑐 (𝑤 up + 𝑤 low )𝑞¤
                                                                                                       We used the joint limit ranges from Haralabidis et al. [2025]
                                                                                                    [2025] (lower body) and Seth et al. [2019] (upper body) which were
                                                                                                    chosen to achieve experimentally measured ranges of motion for
                                                                                                    dynamic tasks. When a joint limit is exceeded, forces are smoothly
                                                                                                    transitioned from zero to their prescribed parameter values (up to
                                                                                                    500 N m rad-1 and 1.0 N m s rad-1 , with transition width of 0.02
                                                                                                    rad).
Fig. S4. We use OpenSim Creator [Kewley et al. 2026] to adjust insertion
points and add wrapping surfaces (depicted by translucent ellipsoids) to the                        E                         Performance Comparison: Fixed Integrator vs Adaptive
upper body musculature, shown without wrapping surfaces (left) and with                                                       Integrator vs MJWarp
wrapping surfaces added (right). For example, wrapping surfaces ensure
bicep muscles produce positive elbow flexion moment arms.                                           We compare Bolt’s performance when using a fixed-step integra-
                                                                                                    tor versus an adaptive-step integrator and with a custom branch
                                                                                                    of MJWarp (extended with the same muscle models). The evalua-
                                                                                                    tions are performed on an NVIDIA RTX 6000 PRO GPU using our
   We perform moment arm calibration for the newly integrated                                       full-body model. Uniform noise is added to the starting positions
upper body musculature (the lower body musculature is inherited                                     and velocities, and uniform random excitations are applied at ev-
from a model whose moment arms have already been validated                                          ery simulation step to ensure world divergence. For the fixed-step
against experimental data). As shown in Fig. S4, we used OpenSim                                    integrator and MJWarp, we set the step-size as the largest value
Creator [Kewley et al. 2026] to adjust the muscle attachment points                                 that ensured numerical stability across all worlds (10,000 Hz for
and wrapping geometry to match the experimental moment arm                                          the fixed-step integrator and 2,500 Hz for MJWarp). We find that
data from Ackland et al. [2008]. Moment arm calibration for the                                     MJWarp’s constraint solver enables larger step-sizes, though at the
deltoid and latissimus muscles are shown in Fig. S5.                                                cost of solving a convex optimization.
                                                                                                       Fig. S6 shows the resulting aggregate real-time factor for each
D               Joint Limit Model                                                                   integrator as a function of the number of parallel environments.
In addition to the musculotendon passive forces, we add a separate                                  Across the entire range of environments, Bolt, when configured
joint limit model to prevent joints from hyperextending, based on                                   with the adaptive-step integrator, provides the highest throughput.
OpenSim’s CoordinateLimitForce. On each limited degree of free-                                     The adaptive integrator is error-controlled and ensures stability
dom, we implement force-based joint limits which smoothly apply                                     at all times, enabling significantly larger time-steps at moments
restorative stiffness and damping forces when joint angles exceed                                   with few contacts, such as the flight phase of a sprint. Furthermore,
their prescribed ranges. Forces are transitioned over a band of width                               as environments finish integrating to the desired time, they are
𝛿𝑡 . We define the upper and lower degrees of activation, 𝑡𝑢 and 𝑡𝑙 ,                               masked out subsequent steps, freeing compute to the remaining

                                                                                               13

                   2k




                                                                                     Max Distance Reached (m)
                                                                      1734x                                     100
Real-time Factor




                   1k                                                                                            50
                                                                      728x


                                                                      184x
                    0                                                                                             0
                        128      512         2k         8k        32k                                                 0                      75k                       150k
                                   Number of Environments                                                                             Training Iteration

                              Adaptive        Fixed          MJWarp                                                             TD3            PPO             SAC


Fig. S6. The adaptive-step integrator (red) efficiently scales to large-scale        Fig. S7. Maximum distance the policies reached in 10 seconds, evaluated
parallel environments, with throughput continually increasing up to nearly           at several training iterations. We find that off-policy RL algorithms, such
1,800× real-time at 32k environments. Across the range of environment                as TD3 (red) and SAC (orange), reached higher asymptotic performance
counts tested, the adaptive integrator outperforms the fixed-step (blue)             than PPO (blue). Converged policies for both TD3 and SAC reached around
integrator and MJWarp (orange).                                                      100m in 10s, whereas converged PPO policies reached around 60m. Note
                                                                                     that each training iteration of PPO required 24× more environment steps.


environments. This is reflected by the fixed-step integrator reaching                Mean Episode Length (%)    100%
peak throughput at 8k environments, compared to the adaptive
integrator at 32k environments.

F                  TD3 vs PPO vs SAC                                                                            50%
We compare policy performance when trained with alternative RL
algorithms, such as PPO [Schulman et al. 2017] and SAC [Haarnoja
et al. 2018] (using the implementations of Amazon FAR et al. [2026]),
against our default choice of FastTD3. As shown in Fig. S7, the off-
                                                                                                                 0%
policy methods (TD3, SAC) optimized our objective more effectively                                                        0                   75k                      150k
than PPO, both requiring fewer environment steps and reaching                                                                          Training Iteration
higher asymptotic performance. This improved optimization was
reflected in more athletic gaits: TD3 and SAC produced qualitatively                                                             Standard Noise             With DEP
similar, dynamic motions, whereas PPO converged to a less dynamic
gait with shorter strides (see supplemental video).                                  Fig. S8. Integrating a DEP controller (blue) into our RL exploration strategy
   In addition, the majority of wall-clock time is spent stepping the                yielded shorter (and noisier) average episode lengths during training than
simulator rather than updating the policy; the improved sample                       the standard noise schedule used in FastTD3 (red). The maximum episode
efficiency of TD3 and SAC translated directly into faster wall-clock                 length is 10 seconds. 25th-75th percentiles are shown in fill.
training (both converged in around 12 hours, whereas PPO required
up to 36–48 hours).
                                                                                     changes in final performance. Furthermore, as shown in Fig. S8 we
G                   DEP Training Results                                             observed shorter average episode lengths under DEP exploration
DEP is an exploration strategy designed to encourage exploration                     due to the model falling more frequently, as high-speed locomotion
in the state space of overactuated systems [Schumacher et al. 2023].                 requires stricter balance than DEP’s exploratory behavior tends to
DEP operates as a separate controller that learns correlations be-                   exhibit.
tween agonist/antagonist muscle pairs, producing coordinated, ex-
ploratory actuation patterns. During experience collection, the DEP                  H                           Training Seed Sensitivity
controller is stochastically substituted in place of the policy to pro-              We evaluate the sensitivity of the training algorithm by examining
vide the action.                                                                     both task performance and the resulting gait asymmetry across
   We integrated DEP into our RL training and evaluated it against                   multiple seeds. As shown in Fig. S9, five independent seeds (trained
the vanilla FastTD3 exploration strategy, but found no improvement                   with FastTD3) all converged to policies achieving similar task per-
in final performance (often converging to similar or slightly lower                  formance, reaching maximum distances between 98 and 101.
returns). Tuning DEP-related parameters (e.g., stochastic switching                     Next, we assess the resulting gait asymmetries across the seeds.
probability and DEP update parameters) yielded no meaningful                         While perfect gait symmetry is unrealistic and not observed even

                                                                                14

                                                                                                                                             101.1                                              Hip Flexion                                 Hip Adduction                                         Hip Rotation
 Max Distance Reached (m)


                             100                                                                                                             98.3
                                                                                                                                                                                      90                                         20                                           40




                                                                                                                                                          Angle (deg)
                                                                                                                                                                                      30                                          0                                                0

                                   85
                                                                                                                                                                            −30                               −20                                           −40
                                                                                                                                                                               0%              25% 50% 75% 100% 0%                           25% 50% 75% 100% 0%                                  25% 50% 75% 100%
                                                                                                                                                                                                                                             Gait Cycle (%)
                                                                                                                                                                                                                            With Arm Muscles                    Welded Arms
                                   70
                                     10k                                         80k                                                  150k
                                                                          Training Iteration                                                              Fig. S11. Omitting the upper body musculature and kinematics (blue) results
                                                                                                                                                          in different lower-body motion compared to the model with arm muscles
Fig. S9. Performance on the 100m task (measured as the maximum distance                                                                                   (red). While hip flexion (left) and hip rotation (right) angles largely agree,
reached in 10 seconds) is consistent across training iterations for five inde-                                                                            hip adduction (middle) is consistently more positive for the welded-arm
pendent seeds (shown in different colors), converging to similar maximum                                                                                  model. 25th-75th percentiles are shown in fill.
distances between 98–101m.
                                                                                                                                                                                             Hip Flexion Angle                            Hip Flexion Moment                                  Ground Reaction Force
                                                                                                                                                                            100.0                                                 500                                                       1.5




                                                                                                                                                                                                                                                                   Forward (BW)
                                                                                                                                                                                                                   Moment (Nm)
                                           Seed 1                Seed 2                Seed 3                  Seed 4               Seed 5




                                                                                                                                                          Angle (deg)
                                  100
                    Hip Flexion




                                                                                                                                                                                 37.5                                                 0                                                     0.0
                                   25
Angle (deg)




                                  −50                                                                                                                                    −25.0                                                   −500                                             −1.5
                                  100                                                                                                                                                       Knee Flexion Angle                       Knee Flexion Moment
                                                                                                                                                                                      150                                         300                                                       8.0
               Arm Flexion




                                                                                                                                                                                                                   Moment (Nm)




                                                                                                                                                                                                                                                                            Vertical (BW)
                                                                                                                                                                        Angle (deg)
                                    0
                                                                                                                                                                                       75                                             0                                                     4.0
                             −100
                                 0%     25% 50% 75% 100% 0%   25% 50% 75% 100% 0%   25% 50% 75% 100% 0%     25% 50% 75% 100% 0%   25% 50% 75% 100%
                                                                                    Gait Cycle (%)
                                                                                                                                                                                        0                                        −300                                                       0.0
                                                                                     Right           Left                                                                                   Ankle Flexion Angle                     Ankle Flexion Moment
                                                                                                                                                                                       40                                         100                                                       0.6




                                                                                                                                                                                                                   Moment (Nm)




                                                                                                                                                                                                                                                                   Lateral (BW)
                                                                                                                                                                  Angle (deg)




Fig. S10. The lower body motion, reflected in the right/left (red/blue) agree-                                                                                                        −5                                         −200                                                       0.0
ment in hip flexion kinematics (top), is both symmetric and consistent
across all five seeds. The upper body motion, shown as arm flexion angles                                                                                                        −50                    −500                    −0.6
                                                                                                                                                                                    0% 25% 50% 75% 100%     0% 25% 50% 75% 100%     0% 25% 50% 75% 100%
(bottom), is less symmetric and occasionally exhibits pronounced arm swing                                                                                                                                                                     Gait Cycle (%)
(e.g., seeds 2 and 5).                                                                                                                                                                                        Control                     Rigid Tendon    Zero Pennation                          MuJoCo




                                                                                                                                                          Fig. S12. We find only slight differences in the joint kinematics (left), joint
in real sprinters [Bissas et al. 2022], we expect our musculoskele-                                                                                       moments (middle), and ground reaction forces (right) when ablating elastic
tal model to exhibit some degree of symmetry in a maximum-                                                                                                tendons (blue), fixing pennation angles (orange), and using solver-based
performance sprinting gait (without an explicit symmetry reward)                                                                                          constraints (green) compared to the control (red). Inspection of the contact
since a more symmetric gait is biomechanically advantageous.                                                                                              forces and joint moments did not reveal significant difference between the
   As demonstrated in Fig. S10, across multiple seeds, we found                                                                                           force-based (red, blue, orange) and solver-based constraints (green).
lower-body motion and task performance was consistent, with most
variance appearing in the upper-extremity motion. Since the upper
body contributes to the reward less than the lower body, this may                                                                                            We note that this effect may not be substantial, as our sprinter
explain the increased variance in the upper body.                                                                                                         model has abdominal and extensor muscles with relatively high
                                                                                                                                                          force capacity. These lumbar muscles may be sufficiently strong to
I                             Additional Ablation: Upper Body Musculature                                                                                 provide the necessary torso counter-rotation on their own, poten-
Arm movement is important for top-speed sprinting, as it provides                                                                                         tially explaining the lack of pronounced arm swing in some policies
counter-rotational forces that offset the angular momentum from                                                                                           (see Fig. S10).
the lower body.
   We evaluate the effect of arm musculature on the lower body                                                                                            J                       Joint Kinematics for Ablation Studies
kinematics of the sprint by removing the upper body musculature                                                                                           As mentioned in the main text, we do not see significant differ-
and welding/fusing the shoulder and elbow joints. As demonstrated                                                                                         ences in visual output when ignoring tendon compliance and fixing
in Fig. S11, while the hip flexion and rotation angles are largely                                                                                        pennation angles (though rigid tendons resulted in more stride vari-
unaffected, the hip adduction angles are more positive when the                                                                                           ance). In Fig. S12 we find joint kinematics, moments, and ground
arms are welded. With the loss of the counter-rotational arm swing,                                                                                       reaction forces are comparable across the three configurations, with
the policy may be using increased hip adduction to help compensate                                                                                        the vertical ground reaction force being weaker with the MuJoCo
for the resulting angular momentum that would otherwise be offset                                                                                         constraint solver (likely due to the model running slower). Note that
by the arms.                                                                                                                                              we only plot flexion/extension angles, which are not significantly

                                                                                                                                                     15

                                   Hip Flexion Angle                         Hip Flexion Moment                                Ground Reaction Force
                  100.0                                                500                                                   1.5                            affected by lateral variability of strides. In addition, when the joint




                                                                                                    Forward (BW)
                                                        Moment (Nm)
Angle (deg)




                                                                                                                                                            limits are not active, the primary torques acting on the joints are
                       37.5                                              0                                                   0.0
                                                                                                                                                            due to the muscles, so similar joint moments are to be expected.
               −25.0                                                  −500                                         −1.5
                                  Knee Flexion Angle                      Knee Flexion Moment                                                               K   Joint Kinematics for Hamstring Studies
                            150                         Moment (Nm)    300                                                   8.0




                                                                                                             Vertical (BW)
              Angle (deg)




                                                                                                                                                            After tightening the hamstring muscles, our simulator predicts that
                             75                                          0                                                   4.0                            the “mild” tight hamstring condition did not affect speed signif-
                                                                                                                                                            icantly, but increase stride frequency. However, the severe case
                              0                                       −300                                                   0.0
                                  Ankle Flexion Angle                    Ankle Flexion Moment                                                               (20% shorter tendon) resulted in a much slower policy with signif-
                             40                                        100                                                   0.6
                                                        Moment (Nm)




                                                                                                    Lateral (BW)
                                                                                                                                                            icantly higher knee flexion moments (Fig. S13), due to the tight
        Angle (deg)




                            −5                                        −200                                                   0.0                            hamstring preventing the knee from fully extending, resulting in
                                                                                                                                                            shorter strides.
                       −50                    −500                    −0.6
                          0% 25% 50% 75% 100%     0% 25% 50% 75% 100%     0% 25% 50% 75% 100%
                                                                                 Gait Cycle (%)
                                                  Control                    10% Shorter Tendon   20% Shorter Tendon




Fig. S13. Our simulator predicts that excessively tight hamstrings (orange)
results in lower hip flexion angles (top row, left column) and greater knee
flexion moments (middle row, middle column) compared to the control (red)
and mild hamstring tightness model (blue). As a result of the slower running
speed, the model with excessively tight hamstrings produces lower ground
reaction forces (right).




                                                                                                                                                       16

