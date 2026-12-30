<!-- source: library/preprints/arXiv/2026/2026 - The Developing Landscape of Sports Analytics Pedagogy in Higher Education - Glazer et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.45499 -->
<!-- authors: Amanda Glazer; Scott Powers; Ronald Yurko -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-30; equations, tables and figures are NOT preserved - consult the PDF for those -->

# The Developing Landscape of Sports Analytics Pedagogy in Higher Education

                                           The Developing Landscape of Sports Analytics Pedagogy
                                                           in Higher Education
                                                                    Amanda Glazer1 , Scott Powers2 , Ronald Yurko3 *
                                                        1
                                                            Department of Statistics & Data Science, The University of Texas at Austin
arXiv:2612.45499v1 [stat.OT] 28 Dec 2026




                                                                     2
                                                                       Department of Sport Management, Rice University
                                                             3
                                                               Department of Statistics & Data Science, Carnegie Mellon University



                                                                                                   Abstract
                                                       Sports analytics courses and degree programs have grown rapidly over the past decade,
                                                   driven by demand for data science talent across the sports industry. Despite this growth, sports
                                                   analytics has received little attention as a pedagogical subject. In this paper, we provide an
                                                   introduction to sports analytics pedagogy for college and university instructors. First, we give
                                                   an overview of sports analytics as a discipline and its history within statistics. We then present
                                                   results from a survey of instructors covering 38 sports analytics courses across 31 institutions.
                                                   Our survey reveals a rapidly developing landscape: almost a third of courses were offered for
                                                   the first time within the past year, and courses vary widely in their departments, prerequisites,
                                                   content, and structure. Most courses focus on answering meaningful sports questions, and
                                                   nearly all use projects to assess student learning. The most common challenge reported was
                                                   students’ varying levels of statistical and programming background. Drawing on our teaching
                                                   experiences, we offer recommendations for addressing these challenges and highlight publicly
                                                   available datasets and teaching resources. We conclude by arguing how sports analytics offers
                                                   an engaging pathway into statistics and data science for all students, not only those pursuing
                                                   careers in sports.


                                           1      Introduction
                                           Sports and statistics have long been intertwined. As early as the mid-nineteenth century, Henry
                                           Chadwick adapted the cricket box score to baseball [Pesca, 2009], giving American newspaper
                                           readers a numerical summary of a game they had not attended, allowing statistics to tell the story
                                           of the game. A century later, military operations researchers focused on sports in their spare time,
                                           publishing influential work on platoon advantage and optimal football strategy in the 1950s [Mottley,
                                           1954, Lindsey, 1959]. By the 1970s, baseball batting averages had become a canonical teaching
                                           example for empirical Bayes estimation [Efron and Morris, 1975], demonstrating how sports data
                                           could illustrate fundamental ideas in statistical theory. And in the early 2000s, Moneyball [Lewis,
                                           2004] brought widespread public attention to the value of statistical thinking in building a winning
                                               * All three authors contributed equally to this work.



                                                                                                       1

sports team. Today, nearly every professional sports franchise employs a dedicated analytics staff,
with the pipeline to fill these roles increasingly coming from universities. One of the authors
maintains a manually curated sport analytics job board that has recorded 1,430 job postings in sport
analytics between 2024 and 2026 [Powers, 2026]. To meet this demand, sports analytics courses
and degree programs have grown rapidly over recent years.
    Despite this growth, sports analytics has received comparatively little attention as a pedagogical
subject. Beyond preparing students for careers in an expanding industry, sports analytics offers
an engaging way to teach statistics and data science more broadly. Detailed, publicly-available
sports data motivate complex statistical topics and provide practice working with messy real-world
datasets, giving students opportunities to develop original research questions, communicate their
findings to a wide audience, and build intuition for when various statistical methods are most
appropriate. These benefits of teaching sports analytics overlap with the goals and recommendations
of the 2016 Guidelines for Assessment and Instruction in Statistics Education (GAISE) College
Report endorsed by the American Statistical Association [Carver et al., 2016]. These courses can
take on a number of different structures depending on their goals and audience.
    The academic literature on sports analytics pedagogy is sparse, though growing. Most relevant to
our current study, Havstad [2024] explored how sports analytics and general statistics courses differ
in their methods and pedagogy, through interviews with sports analytics experts and an analysis of
three online sports analytics courses offered through the University of Michigan. They conclude
with a proposal for a sports analytics course at California Polytechnic State University, San Luis
Obispo (which has since been developed and is currently taught annually). Other work has used case
studies to examine the benefits of incorporating sports analytics projects into undergraduate courses,
including machine learning [Zhao and Zhu, 2025] and introductory statistics and data science
[Albert, 2002, Wathen and Rhew, 2019, Sharef et al., 2020]. A separate thread of the literature has
focused on the importance of teaching quantitative methods to sport management students [Barneva
and Brimkov, 2019, Wanless and Naraine, 2021, Pifer et al., 2023, Baker, 2023, Congelio, 2024].
Altogether, this work highlights the growing recognition that sports analytics has pedagogical value
across a range of educational contexts, yet no study has systematically characterized the landscape
of sports analytics courses as they are currently taught across universities. This paper aims to fill
that gap.
    In this paper, we provide an overview of sports analytics as a pedagogical subject for all college
and university instructors. The objectives and contributions of this paper are to:

   1. Provide an accessible overview of sports analytics as a discipline for educators;

   2. Characterize the current landscape of sports analytics courses (including common structures,
      content, and challenges)

   3. Introduce a publicly available repository of syllabi and course materials from existing sports
      analytics courses (https://ryurko.github.io/sports-analytics-pedagogy/), which
      instructors can draw on directly when developing or revising their own courses;

   4. Share recommendations and key principles for designing and teaching such a course.

    We begin in Section 2 with a brief historical overview of the role of statistics in sports, and then
outline distinctions from other fields to clarify what we mean by sports analytics. To understand


                                                   2

the current landscape of sports analytics courses, we conducted a survey of instructors currently
teaching sports analytics in higher education. In Section 3, we present findings on the common
content, structures, and challenges that emerged across these courses. In Section 4, we present
detailed recommendations and resources for educators teaching a course in sports analytics. Finally,
we conclude with a discussion of sports analytics pedagogy in Section 5 and encourage other
educators and institutions to consider the benefits of teaching a sports analytics course.


2     What is sports analytics?
By sports analytics, we mean:

      the quantitative analysis of in-game sports data for measuring, predicting, and improv-
      ing team and individual performance in competitions.

Fundamentally, it is about understanding how to win more games. For professional sports teams,
the primary applications are player evaluation, player development, and in-game strategy. A
distinguishing feature of sports analytics is that the outcomes of interest can typically be measured
in units of wins or points, which are strongly tied to wins. The rules of competition, and how to win
the competition, are paramount to sports analytics.

2.1    Statistics in sports
Historically, the roots of sports analytics reach deeply into statistics and related disciplines. The
earliest academic publications came from operations research, with Mottley [1954] arguing that
football and basketball coaches could improve their strategies by analyzing data from play outcomes,
Lindsey [1959] analyzing the platoon advantage in baseball, and Lindsey [1963] presenting the first
baseball run expectancy matrix and illustrating how it could inform team strategies. Within statistics,
Reep and Benjamin [1968] documented that the distribution of passes per possession in soccer
closely followed a negative binomial distribution, and Efron and Morris [1977] demonstrated how
shrinkage estimation (via the James-Stein estimator) could improve predictions of player batting
averages in baseball.
    Sports analytics owes much of its growth to contributions from outside academia. Bill James
famously did much of his baseball writing [James, 1985] while working night shifts as a security
guard. Among James’ contributions were the ‘Runs Created’ formula for linking individual batter
performance to team run scoring and the Pythagorean formula for linking team run scoring to
winning percentage. These writings influenced Billy Beane, who influenced the rest of the sporting
world during his time as the Oakland Athletics’ general manager, as chronicled in Moneyball [Lewis,
2004]. While James lacked formal statistical training, he excelled at asking good research questions
and communicating his findings to a broad audience.
    Meanwhile, statisticians’ fascination with sports continued to grow. The American Statistical
Association founded its Section on Statistics in Sports in 1992. Dixon and Coles [1997] proposed a
specialized bivariate Poisson model for the distribution of soccer match scores. Berry et al. [1999]
designed a method to compare player performance across time and estimate the effect of aging on
performance. Glickman [1999] developed an algorithm for estimating a dynamic paired comparison
model of large competitor groups, with applications to chess and tennis, building on Bradley and

                                                  3

Terry [1952] and Elo [1978]. The Journal of Quantitative Analysis in Sports, the first journal
dedicated to statistics in sports, published its first volume in 2005. The inaugural New England
Symposium on Statistics in Sports and the first MIT Sloan Sports Analytics Conference both came
in 2007.
    For most of the history of sports analytics, data came from manual recording by human observers.
One of the earliest ways people consumed sports data was through box scores, which summarize a
game with several counting statistics and were popularized in the United States by Henry Chadwick,
who adapted them from cricket scorecards [Pesca, 2009]. Beginning in the late twentieth century,
companies such as STATS Inc. and Opta employed trained observers to log play-by-play and
event data, and volunteer efforts such as Retrosheet digitized historical baseball games. The
role of data in sports expanded when leagues invested in computer vision to generate data on
a scale that surpassed what human observers could record. In 2006, Major League Baseball
(MLB) unintentionally exposed PITCHf/x pitch-tracking data to the public through an API that
did not require authentication. Recognizing the need for specialized skills to leverage these data,
professional sports teams ramped up their hiring of data scientists to build out large research and
development departments. In 2018, the National Football League (NFL) debuted the Big Data Bowl,
providing player tracking data and prize money for what has become the largest annual research
competition in sports analytics [Lopez et al., 2024]. The more complex data attracted the attention
of computer scientists and increased the importance of machine learning methods. For example,
Decroos et al. [2019] used a gradient boosting model to evaluate soccer players based on event data,
and Fernandez and Bornn [2018] combined a parametric pitch control model with a neural network
for pitch value to quantify space creation in soccer using tracking data.

2.2    Modern sports analytics methods
One of the most important challenges for professional sports teams is the projection of player
performance. Teams regularly commit hundreds of millions of dollars on long-term contracts in
free agency despite significant uncertainty about how the player will perform. Outcomes of player
entry drafts can swing the fortunes of franchises, and player evaluation is critical for trade decisions.
Decision-makers need to combine noisy information from different sources, including the subjective
opinion of expert scouts. The problem lends itself well to Bayesian modeling, and in recent years
many teams have migrated their projection systems to Bayesian frameworks and advertised job
postings preferring candidates with Bayesian expertise.
    Sports boast increasingly rich datasets thanks to their controlled environments and technological
advancements. Center-of-mass player- and ball-tracking data have enabled more granular measure-
ments of player actions in baseball [Swartz et al., 2017], basketball [Cervone et al., 2016], football
[Yurko et al., 2020], golf [Broadie, 2012], hockey [Arsenault et al., 2024], soccer [Fernández
et al., 2021], and tennis [Kovalchik, 2023]. Foundational research about the mechanics of game
play feeds better data into player projections and other downstream applications. Because of the
magnitude of the data and the complex relationships between player movement and outcomes, these
foundational models often favor machine learning approaches such as deep neural networks or
tree-based methods with careful feature engineering. MLB and the National Basketball Association
(NBA) have even introduced skeletal player-tracking data via pose estimation from markerless
motion capture, presenting further possibilities and challenges for researchers in sports analytics.
    Despite the prominence of large-scale tracking data at the forefront of sports analytics, core

                                                   4

concepts remain valuable for students learning about the field. Sports teams need to evaluate player
talent by interpreting finite samples of performance against varying levels of competition. The
former complication motivates regression to the mean, and the latter complication motivates the
Bradley-Terry model [Bradley and Terry, 1952] and its many extensions. Hierarchical linear models
combine both of these concepts into a single framework and have broad applications in sports
[Casals et al., 2025] because of the need to model players belonging to league populations. In sports
analytics, researchers have several options for estimating multilevel models: Generalized linear
mixed-effects models (GLMMs), Bayesian hierarchical linear regression, and ridge regression can
all achieve similar outcomes. Instructors of sports analytics classes have the challenge and the
opportunity to choose which of these approaches to show their students, and possibly how to convey
the relationships between these models.
    Sports also lend themselves particularly well to Markov chains and their extensions, such as
Markov reward processes and Markov decision processes (MDPs). The structures of games often
align well with the concept of states and transitions between them. The game state might describe
the information captured by the scoreboard and perhaps more granular information about what
is happening in the game. Baumer et al. [2023] highlight win probability and the expected value
of a game state as two of four big ideas in sports analytics (the two others being sports betting
market data and team strength; see Bradley-Terry and its extensions). For sports well described as
transitions between discrete events (e.g., baseball, football, volleyball), Markov models provide a
path to estimating both win probability and state value.
    For sports with less descriptive stoppages of play (e.g., basketball, soccer), discrete states fail to
capture the interesting dynamics of game play. For these sports, supervised learning techniques
from machine learning provide a more feasible path to estimating win probability and state value.
The introduction of player- and ball-tracking data has provided many other applications of statistical
machine learning in other sports—for example, predicting the expected outcome of a baseball pitch
based on its flight characteristics [Swartz et al., 2017]. Gradient boosting is a frequently useful
algorithm in the sports analytics tool belt, although in this case sports is simply an application
domain for the technique.
    Finally, we return to the three applications of sports analytics listed at the beginning of this
section. Whereas player evaluation asks an observational question (how good is this player?),
in-game strategy (how will our decision affect our win probability?) and player development (how
will our intervention affect the player’s performance?) tend to elicit causal questions. Because
sports analytics almost always concerns itself with observational data, causal inference can help
answer these research questions. At minimum, students stand to benefit from causal thinking (if
not formal causal inference frameworks) so that they avoid the pitfall, for example, of concluding
that football teams should attempt more rushes because that is correlated with winning. In this case,
causality flows the opposite direction.

2.3    Defining sports analytics as an area of study
Academic degree programs in sports analytics are a new phenomenon in the past decade. Syracuse
University introduced the first undergraduate sports analytics major in 2017, followed by Rice
University in 2022 and by the University of North Carolina at Charlotte and the University of
Delaware in 2025. The University of Mississippi and Syracuse University launched online master’s
degrees in sports analytics, and numerous master’s programs offer specializations in sports analytics.

                                                    5

In 2026, four universities opened searches for tenure-track faculty with specific expertise in sports
analytics (Iowa State University, University of Michigan, Purdue University, and UNC-Charlotte).
    The growing recognition of sports analytics as an academic field reflects that it is more than just
another application of statistics and data science. At the beginning of this section, we described
sports analytics, in its purest form, as the quantitative analysis of in-game sports data for measuring,
predicting, and improving team and individual performance in competitions. In what follows, we
draw distinctions between sports analytics and related fields while acknowledging that the dividing
lines are sometimes blurred.
    Sports analytics is distinct from statistics (applied to sports). As illustrated by Bill James’
influence on baseball, much of sports analytics is about asking good research questions, not just
developing the statistical methods to answer them. Supporting team decision-making requires
critical thinking about the consequences of violated modeling assumptions when bridging the gap
from Model Land to decision-making in the real world [Thompson, 2022]. Success in a sports
analytics career also presents distinct challenges in communication because decision-makers in
leadership positions have traditionally come from non-academic backgrounds. The training and
experiences of players, coaches, and scouts are very different from the training and experiences of
data scientists, meaning that the data scientist often needs to communicate their perspectives and
results to people with different worldviews.
    Sports analytics is distinct from sports science, exercise science, and performance science.
Sports science and related fields tend to focus more on data collected outside of game context,
pertaining to physical output rather than game outcomes. These can intersect with sports analytics,
especially as technology avails more expressive in-game data at scale to sports analysts. For
example, sports biomechanists traditionally researched small datasets painstakingly collected in
laboratory environments, and computer vision is now providing in-game limb tracking data at scale,
for which the analysis requires sophisticated data science skills. Effective research in this area
demands collaboration between experts in sports analytics and experts in biomechanics.
    Sports analytics is distinct from data analysis in sport management. Sport management tends to
focus less on in-game data and more on business outcomes, such as fan engagement and revenue
generation. Whereas sports analytics focuses specifically on the competition on the field, sport
management concerns itself more with the organizations and markets surrounding the competition
on the field.


3    Survey of classes
Inspired by previous surveys on teaching Bayesian statistics [Dogucu and Hu, 2022] and data
visualization [Branson et al., 2025], we surveyed instructors to learn more about how sports analytics
is currently taught at colleges and universities. We sent our survey directly to a convenience frame
of known instructors, with reliance on snowball sampling to broaden submissions, as well as two
relevant American Statistical Association email lists: (1) Section on Statistics in Sports and (2)
Section on Statistics and Data Science Education. The collection protocol was approved by the
Carnegie Mellon University Institutional Review Board (STUDY2026_00000079). Overall, we
received submissions on 38 courses from 31 unique schools with answers to questions spanning
course context, instructor background/motivation, course structure/content, and challenges. The
raw survey results, along with the code to generate all of the presented summaries and figures, are

                                                   6

available on GitHub (https://github.com/ryurko/teaching-sports-analytics). Inspired
by Colando and Hardin [2024], we also created a sports analytics course catalog (https://ryurko.
github.io/sports-analytics-pedagogy/) linking to course syllabi and materials provided by
instructors for public access.

3.1    Course context
To illustrate the recent growth in sports analytics courses, Figure 1 displays the cumulative percent-
age of courses by the number of years each has been offered at its home institution. Only 9 (23.7%)
courses have been offered for more than six years; most have been introduced recently, with the
pace of new offerings accelerating over that period. Our survey included 12 (31.6%) courses offered
in just the past year. Table 1 shows how often these courses are offered. Just over half are offered
once a year. Some courses are offered every semester, but it is slightly more common for courses
to be offered every other year or less frequently. Figure 2 displays the distribution of the average
number of students in each class. Most courses are small, with 26 (68.4%) having fewer than 30
students, though two courses have 100 or more students.

                                     100%
             Cumulative percentage




                                     75%




                                     50%




                                     25%




                                      0%
                                            more than 6 years   4−6 years         2−3 years   0−1 years
                                                                       Years offered

Figure 1: Distribution of how long courses have been offered at their home institutions. We express
this distribution as a cumulative percentage over the number of years to visualize the growth in the
number of sports analytics classes over time.

    We are also interested in understanding how many sports analytics courses are taught by statistics
and data science departments, versus other departments such as mathematics or sports management.
We observed 19 unique department names that span various subjects such as statistics, data science,
mathematics, sport management, business analytics, and variants of these terms. We identified 20
(52.6%) courses that were taught by statistics and/or data science departments based on identifying
department names that included either “stat” or “data sci” in their name, similar to Branson et al.
[2025]. Table 2 displays the counts by course level and department type. The majority of courses
(28, 73.7%) were for undergraduates, with a slightly higher fraction (15, 53.6%) taught by statistics

                                                                            7

     Table 1: Distribution of cadence at which courses are offered at their home institutions.

                                      Cadence of course offering                      Number of courses (%)
                                      Every semester                                                   7 (18.4%)
                                      Once a year                                                     20 (52.6%)
                                      Every other year                                                 8 (21.1%)
                                      Less frequently than every other year                            3 (7.89%)




                                     20%
             Percentage of courses




                                     15%



                                     10%



                                     5%



                                     0%

                                           Fewer than 10     10−19      20−29        30−49       50−99     100 or more
                                                                Average number of students in class

               Figure 2: Distribution for the average number of students in each class.

and/or data science departments. Of the graduate-only courses (4, 10.5%), they belonged more often
to statistics and/or data science departments, while the cross-listed courses (6, 15.8%) belonged
more often to other types of departments. For additional context, Figure 3 displays the instructor’s
target audience for the course (the instructor could select more than one option). The most common
target audiences were “students interested in working in sports analytics” (26, 68.4%), statistics
and/or data science majors (24, 63.2%), and “students getting exposure in sports analytics” (23,
60.5%), which are not mutually exclusive.

Table 2: A breakdown of the 38 sports analytics courses by student level, and whether or not the
course was taught by a statistics and/or data science department.

        Student level                                      Statistics & Data Science         Other Departments           Total
        Undergraduate only                                             15                             13                  28
        Graduate only                                                   3                              1                   4
        Both                                                            2                              4                   6

    The variety of departments teaching sports analytics is also reflected in the prerequisites for
the course. Figure 4 displays the number of courses that required different levels of prerequisites,

                                                                             8

                Students interested in working in sports analytics


                           Statistics and/or Data Science majors


                    Students getting exposure in sports analytics


                                  Business or Economics majors


                                         Sports Analytics majors


                                       Computer Science majors


                                     Sports Management majors


                               First year undergraduate students

                                                                     0%    20%       40%          60%
                                                                          Percentage of courses

Figure 3: Percentage of sports analytics courses aimed at each listed target audience. Note that an
instructor could select more than one option.

spanning levels of technical background. The majority of courses (25, 65.8%) required an introduc-
tory statistics or data science course while 9 courses (23.7%) were themselves introductory without
prerequisite. Prior experience with basic R programming was required in more courses (18, 47.4%)
compared to basic Python programming (5, 13.2%) or familiarity with Excel (2, 5.26%). Most
courses did not require the survey’s listed mathematics and theory prerequisites that are typically
expected in an upper-level statistics course. Undergraduate-level mathematical statistics was consid-
ered a prerequisite in only 5 courses (13.2%), with linear algebra (3, 7.89%) and calculus-based
probability theory (2, 5.26%) required in even fewer courses.

3.2    Instructor background/motivation
The instructors of nearly all courses indicated that they were faculty (36, 94.7%), with graduate
students teaching the other two courses. Figure 5 displays the breakdown of the instructors’
backgrounds given the survey options. For most courses, the instructor identified as someone
who actively publishes sports analytics research (28, 73.7%) and/or uses sports datasets for class
examples (27, 71.1%). A smaller fraction (12, 31.6%) of instructors indicated that they had
previously worked part-time, interned or consulted in the sports industry (i.e., for a professional
or collegiate team, media or vendor) with an even smaller portion (6, 15.8%) having full-time
experience. A single instructor indicated a 12-year experience as a high school football and baseball
coach prior to teaching in college, while another indicated that they were a “clinical athletic trainer
and biomechanist by training” tasked with running a sports analytics degree program.

3.3    Course structure and content
We also asked instructors to pick which of the two categories below most closely matched the
primary purpose of their sports analytics course:

                                                                 9

                 Introductory statistics / data science course

                                       Basic R programming

                                           Linear regression

                           None (it's an introductory course)

                                                    Calculus

                Mathematical statistics (undergraduate level)

                                 Basic Python programming

                                               Linear algebra

                             Machine learning fundamentals

                                        Familiarity with Excel

                          Calculus−based probability theory

                                                                 0%           20%         40%           60%
                                                                  Percentage of courses with prerequisite

Figure 4: Percentage of sports analytics courses that require each prerequisite that were available to
select from in our survey. Note that an instructor could select more than one option.


                            Actively publish sports analytics research



                Educator that uses sports datasets for class examples



                             Currently or previously worked part−time



                              Currently or previously worked full−time



                                                                 Other


                                                                         0%         20%   40%      60%
                                                                                Percentage of courses

Figure 5: Percentage of sports analytics courses taught by an instructor with the considered
background. Note that an instructor could select more than one option.


   1. A statistics or data science course using sports examples to teach core methods, or

   2. A sports analytics course focused on answering meaningful sports questions, with relevant
      methods taught to address those questions.

The latter sports-first category was the most popular option, with 24 (63.2%) courses compared to
9 (23.7%) in the former category. Five courses were submitted as “other” with one indicating the
course is “a balance between both” and another describing it as teaching a “high level of math and

                                                                 10

stats in sports analytics.” The three remaining others had unique focuses such as “providing sport
management students with statistical tools”, “an introductory course to human performance”, and
“consulting with campus teams.”
    Table 3 displays the breakdown of course components. Almost all classes contained lectures (36,
94.7%), and a high fraction (26, 68.4%) included student-led projects. Other popular components
included labs (21, 55.3%; i.e., in-class data analysis) and guest talks from industry professionals
(21, 55.3%). A smaller number of classes featured projects with school athletics (11, 28.9%) or
projects with external partners (6, 15.8%; e.g., professional sports teams/leagues).

   Table 3: Number (percentage) of sports analytics courses including each course component.

 Course Component                                                          Number of courses (%)
 Lectures                                                                                 36 (94.7%)
 Student-led projects                                                                     26 (68.4%)
 Guest talks from industry professionals                                                  21 (55.3%)
 Labs                                                                                     21 (55.3%)
 Projects provided by instructor                                                          12 (31.6%)
 Projects with school athletics                                                           11 (28.9%)
 Discussion-based seminars                                                                 7 (18.4%)
 Projects with external partners                                                           6 (15.8%)
 Other                                                                                     1 (2.63%)

    We asked survey respondents to indicate which topics their courses covered from a list spanning
general statistics and data science methods, as well as specific sports analytics questions of interest.
Figure 6 displays the number of courses covering each topic. The most popular sports-specific topics
were win probability and the expected value of discrete game states, two closely related concepts.
The most popular general statistical method was linear regression. More advanced methodological
topics such as mixed-effects/multilevel models, spatio-temporal statistics, and state-space models
were covered less frequently, which is consistent with the prerequisites shown in Figure 4.
    Figure 7 breaks down the sports that were used in the courses as examples, data sources, or
case studies. Basketball, baseball, and American football were the most popular sports, followed
by soccer. Write-in sports included rugby, Australian-rules football, cross country, and even board
games. All but one course used publicly available sports data. Smaller fractions of courses used
datasets from their institution’s athletic programs (9, 23.7%) or proprietary datasets provided by
external partners (7, 18.4%). One submission indicated the course used data that the instructor
collected.
    Figure 8 shows the percentage of courses which use different programming languages or
software. The most popular choice was R (31, 81.6%), followed by Excel (19, 50%) and then by
Python (11, 28.9%). There were a number of languages/software choices used by only one or two
courses, which may be driven by school and department preferences. For most courses (24, 63.2%),
instructors expected students to develop scripts to complete assignments. For smaller fractions of
courses, instructors expected students to insert code into a terminal or notebook interface (7, 18.4%)
or expected no coding from students (6, 15.8%). One course went the other direction, expecting
students to develop software packages.


                                                  11

           Expected value of discrete game states
                                     Win probability
                                  Linear regression
                                       Simulations
                                         Elo ratings
                          Regression to the mean
                                Hypothesis testing
               (Regularized) Adjusted Plus−Minus
                              Strength of schedule
                              Player−tracking data
                     Machine learning techniques
                        Generalized linear models
    Bradley−Terry models for pairwise comparisons
                                     Sports betting
                Mixed−effects or multilevel models
                                     Markov chains
                        Spatio−temporal statistics
                                              Drafts
                    Hierarchical Bayesian models
                     Generalized additive models
                      Markov decision processes
                                      Aging curves
                              State−space models
                                 Pose/skeletal data
                                                        0%          20%        40%      60%         80%
                                                                     Percentage of courses

                                                             Topic type        Sports    Stats/DS


Figure 6: Percentage of sports analytics courses that cover each topic on the survey. Blue indicates
specific sports analytics questions of interest, and orange indicates general statistics and data science
methods.

                       Basketball
                         Baseball
                American Football
                          Soccer
                          Hockey
                           Tennis
                             Golf
                        Volleyball
                          Softball
                    Track & Field
                       Swimming
                          Racing
                        Lacrosse
                          Esports
                          Cricket
                  Combat sports
                    Field Hockey
                                     0%        25%                50%          75%
                                                       Percentage of courses

Figure 7: Percentage of sports analytics courses that feature the sport in the course (e.g., as examples,
data sources, or case studies).




                                                       12

                                 R

                             Excel

                            Python

                Power BI or Tableau

                              Stan

                              SAS

                           StatKey

                             SPSS

                            Minitab

                              JMP

                              none

                                      0%     20%           40%             60%         80%
                                                   Percentage of courses

Figure 8: Percentage of sports analytics courses that used the listed programming language or
software. Note that an instructor could select more than one option.


    Table 4 shows the number of classes that used each mode of assessing student learning. Projects
were the most popular mode of assessment, featured in 34 (89.5%) courses. Among the courses
with projects, most (22, 64.7%) used groups rather than individual projects. Figure 9 displays the
joint distribution of the size of the project groups (including individual projects) and the class size
for the project courses. Individual projects were more popular for classes of 29 students and fewer,
whereas larger classes more often assigned projects to groups of three or more.

      Table 4: Number (percentage) of sports analytics courses using each assessment method.

 Assessment                                                                      Number of courses (%)
 Project                                                                                     34 (89.5%)
 Homework assignments                                                                        28 (73.7%)
 Attendance / participation                                                                  19 (50.0%)
 In-class quizzes and/or exams                                                               16 (42.1%)
 In-class lab assignments                                                                    11 (28.9%)
 Take-home quizzes and/or exams                                                               5 (13.2%)



3.4     Challenges
Table 5 summarizes the biggest challenges instructors reported, with a large majority (71.1%)
selecting “students’ varying levels of statistical or programming background.” Several other
challenges are not specific to sports analytics, such as designing assessments that fairly evaluate
student learning or managing the amount of grading required. However, keeping course content
up to date (15, 39.5%) and engaging students primarily interested in sports but not analytics (11,

                                                   13

             Average number of students in each project group
                                                                5                                    1                           2


                                                                4        1           1                             1             2           1


                                                                3        2           2               3             1             1


                                                                2        2           2


                                                                1        3           3               5             1


                                                                    Fewer than 10   10−19          20−29         30−49          50−99    100 or more
                                                                                            Average number of students in class


Figure 9: Joint distribution for the average number of students in each class (x-axis) and the average
number of students in each project group (y-axis). Counts are displayed for each class-project size
tile (higher counts are orange).


28.9%) are challenges that are more unique to teaching sports analytics. The latter is of special
interest, since sports analytics can serve as a pathway for exposing students to statistics and data
science topics. Far fewer instructors (6, 15.8%) reported difficulty engaging students primarily
interested in analytics, but not sports.

Table 5: Number (percentage) of sports analytics courses listing each challenge as one of the biggest
challenges facing their course.

 Challenge                                                                                                                              Number of courses (%)
 Students’ varying levels of statistical or programming background                                                                                     27 (71.1%)
 Designing assessments that fairly evaluate student learning                                                                                           19 (50.0%)
 Keeping course content up to date                                                                                                                     15 (39.5%)
 Finding collaborations with athletics departments or teams                                                                                            14 (36.8%)
 Engaging students primarily interested in sports but not analytics                                                                                    11 (28.9%)
 Lack of existing teaching materials or textbooks                                                                                                      10 (26.3%)
 The amount of grading required                                                                                                                        10 (26.3%)
 Finding datasets                                                                                                                                       9 (23.7%)
 Engaging students primarily interested in analytics but not sports                                                                                     6 (15.8%)
 Access to guest speakers                                                                                                                               5 (13.2%)
 Low or inconsistent student enrollment                                                                                                                 2 (5.26%)




                                                                                                         14

4     Lessons from teaching sports analytics
Given the challenges faced by educators in our survey (Table 5), we provide recommendations in
this section based on our own experiences spanning a combined 15 semesters of designing and
teaching sports analytics courses across a range of prerequisite levels. While we believe these
recommendations are useful for educators aspiring to teach a sports analytics course, we recognize
that they are not a panacea for everything that instructors can potentially face. However, we believe
these recommendations can help establish useful principles for designing and teaching sports
analytics courses.

4.1    Handling varying levels of statistics or programming background
The most frequent challenge (noted in 71.1% of responses) from the survey was students’ varying
levels of statistical or programming background. When teaching a new class, it can be difficult
to establish prerequisites because the class does not sit within an established sequence of courses.
However, setting explicit prerequisites (and emphasizing them during the first week of class) allows
instructors to assume a consistent baseline of preparation across students. To help instructors
establish prerequisites, we have provided in Table 6 a breakdown of sports analytics topics and
appropriate levels for covering them, assuming different levels of prerequisites. These topics are
motivated by the ‘big ideas’ considered by Baumer et al. [2023], with our additional inclusion of
player evaluation and roster management, as well as a separate category for spatio-temporal tracking
and pose data. We consider the latter category to be the most advanced topic currently in sports
analytics, making it difficult to cover and teach in a course without any prerequisites. However,
as we stressed before, the other sports analytics topics feature opportunities for instructors across
the range of course levels. Table 6 is not an exhaustive list of all such combinations of topics and
methods but provides appropriate examples for instructors to consider in their courses.
    At some schools, establishing too-advanced prerequisites could lead to low enrollment numbers,
so instructors may prefer to deal with the consequences of varying technical preparedness among
students. This challenge is particularly relevant in sports analytics because the topic tends to attract
two types of students: statistics-first students who are curious about sports and sports-first students
who are curious about statistics. It can be difficult to present material that engages each type of
student without leaving behind the other type of student. Erring on the side of keeping material
accessible to all students risks boring some students.
    For instructors dealing with varied levels of technical preparedness, one solution is to scope
course content so that students can choose the level at which they engage with it. For example, when
presenting new models in class, one idea is to explicitly present multiple layers of understanding.
The first layer is being able to implement the model in R or Python and interpret the results. The
second layer is being able to write down the mathematical specification of the model and explain
its assumptions, as well as the purpose of each parameter. The third layer is understanding the
mechanics of model estimation, which opens the door to extending the model to handle nuanced
properties of the data. Depending on students’ passions and career aspirations, they may prefer
to target different layers of understanding. For instructors who include in-class coding exercises
in their lesson plans, another idea is to provide bonus exercises for students who complete the
core exercises before the rest of class. This presents the most advanced students with intellectually
stimulating challenges instead of a boring wait for the class to catch up.

                                                  15

Table 6: Mapping sports analytics topics to statistics and data science methods across three different
tiers of prerequisites: none, intro stats and data science, or advanced.


Sports Topic                No Prerequisites           Intro Stats and Data        Advanced
                                                       Science

Expected value of game      Counting      outcomes, Logistic    regression,        Markov decision pro-
states                      simple expected value Monte Carlo simula-              cesses (MDPs), gen-
                            calculations,    lookup tions, Markov chains           eralized linear models
                            tables.                                                (GLMs)

Player evaluation           Raw box-score totals, Linear regression, ad- Regularized Adjusted
                            per-game averages, plus- justed plus-minus, re- Plus-Minus (RAPM),
                            minus.                   gression to the mean.  mixed-effects      or
                                                                            multilevel    models,
                                                                            hierarchical Bayesian
                                                                            models.

Team strength               Win-loss %, score differ- Hypothesis testing for Bayesian          state-space
                            ential, Elo ratings.      home-field advantage, models.
                                                      Bradley–Terry models
                                                      for pairwise compar-
                                                      isons.

Roster management           Draft/trade value charts, Monte Carlo draft sim- ML for prospect projec-
                            age vs. production scat- ulations, non-linear re- tions, survival analysis
                            terplots.                 gression curves for peak for career longevity.
                                                      aging.

Sports betting              Converting        money- Hypothesis testing for Bayesian models for de-
                            line/spread        odds, underdog/favorite bias, cision making, predic-
                            calculating      implied simulating betting strate- tive ML forecasts.
                            probabilities.           gies.

Spatio-temporal tracking    -                          Heatmaps, shot charts,      Generalized additive
and pose data                                          distance/speed summary      models (GAMs) for
                                                       stats, Spatial point pat-   shot probability, state-
                                                       terns                       space models, machine
                                                                                   learning (ML) models
                                                                                   of in-play outcomes.




                                                  16

4.2    Engaging students
Related to the challenge of varying levels of student technical preparedness, some survey respondents
found challenges engaging students primarily interested in sports but not analytics (28.9%) or
engaging students primarily interested in analytics not sports (15.8%). In our collective experience
teaching sports analytics, we have picked up on a few tricks for the former problem. It can be helpful
to lean into the sports theme for ancillary features of the class. One of the authors divides students
into teams (named after pro sports teams) and maintains a question scoreboard during lectures to
encourage students to ask more questions. The winning team gets small notebook stickers, inspired
by the helmet stickers awarded for big plays and other achievements in college football. Relatedly,
another author holds a class competition with peer voting to determine the best oral presentation,
which comes with a small extra credit reward. Kaggle-style prediction contests are another idea for
motivating and engaging students.
    Sports analytics lends itself naturally to active learning, which has been shown to improve
student performance in STEM courses [Freeman et al., 2014, Carver et al., 2016]. One of the
authors splits each class session, lecturing on new concepts for the first half and inviting students
to analyze real data in the second half. For example, a lecture might introduce adjusted plus-
minus, after which students fit the model themselves and investigate why Paige Bueckers had a
very low raw plus-minus during her 2025 Rookie of the Year season but a much higher adjusted
plus-minus. Students work through the method just introduced while the instructor and TA circulate
to answer questions. Discussion questions asked throughout the session also give students practice
communicating new ideas.
    Experiential learning extends active learning beyond the classroom by connecting technical
concepts with real-world applications. Similarly to other survey responses, one author runs a
course in which students collaborate directly with the university athletics department on projects.
This includes capstone projects to address research questions posed by administrators and the
coaching staff, as well as weekly responsibilities such as generating reports on upcoming opponents.
Importantly, structuring these partnerships through formal course credit ensures that students gain
valuable hands-on experience for their resume without being subjected to unpaid labor. Beyond
campus partnerships, educators can leverage prominent industry competitions, such as the NFL Big
Data Bowl or Kaggle-style prediction contests, to motivate semester-long projects for students to
build into their portfolio.
    A powerful aspect of sports as a subject of study is that they are unfolding in real time, touching
students’ lives outside of the classroom. To engage sports-first students, it helps to use current
data to illustrate the methods covered in class. Table 7 provides our recommended R packages for
downloading publicly available data from different sports. We also encourage educators to explore
the actively-maintained CRAN Task View on Sports Analytics [Baumer et al., 2026], as well as
the SCORE Network data repository (discussed later). Keeping the data timely invites sports-first
students to participate more in class discussions by sharing their thoughts about the teams and
players who are the subjects of analysis. Awareness of big events on the sports calendar—such as
the Super Bowl, March Madness, and the World Series—can help instructors choose lecture and
assignment themes that relate to things already occupying the mental bandwidth of many students.
    Major storylines and controversies in sports can inspire ad hoc lesson plans that captivate
students. For example, one author capitalized on Caitlin Clark’s historic record-breaking scoring
stretch during her senior year at Iowa in 2024 to teach a lesson on the beta-binomial distribution in


                                                  17

Table 7: Recommended R packages for downloading present-day, publicly available sports data.

                 Sport               R Package(s)           Leagues Covered
                Baseball              sabRmetrics                 MLB
               Basketball          hoopR, wehoop           NBA, WNBA, NCAA
                Cricket                cricketdata         World Cup, IPL, more
                Football          nflfastR, cfbfastR           NFL, NCAA
                  Golf                  golffastr         PGA, LIV, LPGA, more
                Hockey         nhlscraper, fastRhockey        NHL, PWHL
               Motorsport                f1dataR                Formula 1
                 Soccer             itscalledsoccer           MLS, NWSL
                Softball                softballR                NCAA
               Volleyball    rvolleydata, ncaavolleyballr  MLV, LOVB, NCAA


real time that spring. Another excellent opportunity came when former NFL analytics coach Ryan
Paganetti posted a claim on Twitter that the New England Patriots gained an advantage at home
over their opponents by displaying a reverse-perspective video feed of the field goal posts on the
video screen behind the actual posts when opponents attempted field goals. The claim, which was
debunked statistically [Wyner, 2026], provided a good case study for statistical analysis and critical
thinking about claims reported in the news.
    Finally, we emphasize the importance of deliberate thought when choosing which sports to use
as examples when illustrating statistical models in class. The authors have observed that basketball
and football tend to be the most popular sports among students enrolled in sports analytics classes.
However, covering a diverse array of sports can help engage students who might be passionate
about other sports. For example, one author has taught student-athletes who are curious about how
to work with data in their own sports, such as swimming or track and field. There is a tradeoff
between engaging the most students with each example and making all students feel their interests
are represented in the material. We recommend surveying students at the beginning of the course to
identify sports of interest because every group of students is different.

4.3    Keeping up to date in sports analytics
The third-most cited challenge (39.5% of responses) in the survey was keeping course content up
to date. Part of keeping content up to date is using the latest data from the sports being played
while the course is in session, which we mentioned in the previous section as a way to improve
student engagement. For this we recommend the R packages listed in Table 7. Another aspect of
keeping content up to date is staying apprised of the latest developments in sports analytics data
availability and cutting-edge methods. For this, we recommend the sports analytics conferences
listed in Table 8. We also recommend the Wharton Moneyball Podcast which features conversations
between University of Pennsylvania faculty on hot-button sports topics as well as interviews with
practitioners and researchers working on cutting edge sports analytics problems.
     Conferences are particularly important in sports analytics because many students work on
projects that culminate in conference presentations rather than journal publications, and these
conferences attract significant attention from industry professionals. In addition to seeing the latest


                                                  18

Table 8: A collection of notable sports analytics conferences in North America, ordered by their first
year. For each conference we list the month and the location of the most recently announced edition
of the event. We emphasize sport-specific conferences and virtual conferences with bold text.

 Conference                                             First Year   Month        Location
 MIT Sloan Sports Analytics Conference                  2007         February     Boston, MA
 New England Symposium on Statistics in Sports          2007         September    Cambridge, MA
 Saberseminar (Baseball)                                2011         August       Chicago, IL
 SABR Analytics Conference (Baseball)                   2012         March        Phoenix, AZ
 Cascadia Symposium on Statistics in Sports             2016         September    Vancouver, Canada
 Midwest Sports Analytics Meeting                       2016         November     Virtual
 Carnegie Mellon Sports Analytics Conference            2017         October      Pittsburgh, PA
 Connecticut Sports Analytics Symposium                 2019         April        Storrs, CT
 Ohio State Sports Analytics Conference                 2020         April        Columbus, OH
 ITAM Sports Analytics Conference                       2023         November     Mexico City, Mexico
 Rice American Soccer Insights Summit                   2025         March        Houston, TX
 Ontario Universities Sports Analytics Conference       2025         March        Toronto, Canada
 Football Analytics Symposium at Texas A&M              2026         November     College Station, TX


public work in sports analytics, these conferences also present the opportunity to network with
data scientists employed by professional sports teams. In the context of one-on-one conversations
at conferences like these, we have found team staff to be open to connecting and sharing their
experiences in the professional ranks. This can also be a source for recruiting guest speakers, which
we discuss later in more detail.
    Finally, we highlight three specialized journals to watch for readers who want to stay up to date
on the field of sports analytics. The Journal of Quantitative Analysis in Sports, launched in 2005, is
an official journal of the American Statistical Association with a focus on novel interdisciplinary
methodology. The Journal of Sports Analytics, launched in 2015, prioritizes practical applications
of interest to industry practitioners. The Journal of Statistics and Data Science in Sports, launched
in 2026, is the first Diamond Open Access (free to publish and free to read) journal for the sports
analytics community.

4.4    Finding collaborations with athletics
We previously discussed that partnering with the institution’s athletics department and teams
provides an opportunity for experiential learning, but over a third of our survey respondents indicated
that finding collaborations with athletics was a challenge (36.8% of responses). One author of this
manuscript runs a lab-based course at a university with a Division III athletics program. This author
benefited from a direct relationship established by a professor in their statistics & data science
department with the university’s athletics director. From this, the author formed relationships with
various coaching staff and scheduled meetings to discuss opportunities for students. Additionally,
student-athletes brought their own sports analytics questions to the author which helped deepen the
relationship between faculty and coaches. The NFL’s Big Data Bowl also provided motivation to
engage with the coaching staff of the author’s football team, where a “coaching-track” submission


                                                  19

encouraged collaboration with football coaches.
    Forming relationships and connections between faculty and athletics will vary from person-
to-person and institution. The collaboration described in the previous paragraph may not be
possible everywhere, in particular at schools with elite Division I athletics where coaches could
be inaccessible. On the other hand, another author of this manuscript teaches at a Division I
university and has found collaboration with athletics to be relatively easy, with teams providing
datasets for students’ final projects and opportunities for students to present their results. Multiple
athletics teams at this institution employ full-time data analysts, so the interest in analytics and the
infrastructure to support it already existed. This suggests that access depends more on the specific
institution and relationships than on division level alone. One survey respondent teaches a lab-based
course at a university with highly ranked Division I teams across a variety of sports. When prompted
on the survey for advice on teaching sports analytics, they recommended that instructors “start
small” and emphasized that the students’ work should be “actionable, well-communicated analysis
rather than academic exercises” with communication a “core, graded skill, not an afterthought.”
Notably, this respondent also indicated that finding collaborations with athletics was a challenge for
them as well.

4.5    Fairly evaluating student learning
Another common challenge concerns fairly evaluating student learning (noted in 50% of responses)
while managing the amount of grading required (noted in 26.3% of responses). Because AI tools
can now solve most homework problems, which typically target the lower levels of Bloom’s taxon-
omy [Bloom et al., 1956] (remembering, understanding, and applying methods), we recommend
completion-based grading for homework, using it primarily as a tool to check participation and
engagement rather than to assess understanding. Projects, on the other hand, are harder for students
to complete using AI tools than standard homework problems, because they require the higher-order
skills of analyzing data, evaluating modeling choices, and creating original work. They also have
the added benefit of giving students work they can showcase on their resume and in future job
interviews. While most surveyed instructors (89.5%) have used projects in their courses, many
(42.1%) are now incorporating some in-class quizzes and/or exam-based assessment as well. A
challenge with this shift is the lack of readily available exam materials for sports analytics, unlike
the well-established repositories of exam questions available for traditional statistics courses, a
consequence of the broader shortage of sports analytics teaching materials and textbooks.
    We recommend combining these formats to balance grading efficiency with depth of assessment:
in-class quizzes or exams using pencil and paper are the most AI-proof format. Multiple-choice
or numeric-response questions allow for fast grading, making them well suited to checking basic
competency at the remember, understand and apply levels. The more time-intensive grading of
projects can be reserved for establishing deeper understanding at the analyze, evaluate and create
levels. While in-class quizzes or exams do not reflect how students would conduct research or work
in industry and are not well-suited to testing these higher order skills, they ensure a baseline level of
individual understanding that complements the depth projects provide.
    Among surveyed instructors, the most common project group size was three students. Group
size involves a natural trade-off with grading load, which depends heavily on class size. Smaller
groups tend to require more engagement from each student, but in larger classes they may not be
feasible because they multiply the number of projects to grade.

                                                  20

    Randomly assigning students to groups based on shared sport interest can be a useful approach
because it keeps students invested in the subject matter while mirroring real-world work envi-
ronments, where analysts rarely choose their colleagues but share a common focus. Scaffolding
course projects using multiple checkpoints with instructor feedback throughout the term ensures
that projects are well scoped and feasible and that students access their data early. Final projects are
also a key opportunity to teach communication. Written reports and presentations are the typical
ways to do this, but there are other creative options as well. For example, in one author’s course,
students completed a public sharing component, such as a social media post or blog post about their
project, to gain experience communicating their findings to a broader audience.

4.6    Guest speakers
Bringing in guest speakers is an excellent way to inspire students by giving them a window into
what the job actually looks like day-to-day, while also exposing them to the challenges the field
tackles, the real-world communication demands of the job, how organizations are structured, and the
details of the hiring process. Guest speakers also give students the opportunity to ask questions of
someone doing the work directly. The majority of survey respondents (55.3%) indicated that guest
lectures are a component of their sports analytics course. We recommend inviting speakers from
a range of sports and organization types, since the work looks very different across contexts. For
example, a speaker from soccer, where analytics adoption is still limited, would provide a different
perspective than would a speaker from baseball, where front offices run large, established analytics
departments. We recommend 2–4 guest speakers per course. Beyond this range, time is lost that
could go toward teaching more rigorous concepts, and speakers begin to repeat similar points. This
range keeps guest visits to a small share of total class time: a semester typically includes roughly
30 to 45 meetings (for courses meeting two or three times a week, respectively), so even 4 guest
speakers use less than 15% of available class sessions.

4.7    Choice of programming language
In our survey, R was far more popular than Python, which is unsurprising because we relied
primarily on communication channels between statisticians to disseminate the survey. A survey of
computer scientists would lean more toward Python. All three authors of this manuscript use R in
their classes. However, all three of us have thought about transitioning to Python.
    Based on conversations with industry professionals, the authors are aware of at least three MLB
teams that have transitioned or are currently transitioning their data science tech stack from R
to Python. As a general rule, Python is faster for computation, particularly data wrangling. We
believe this reflects the need for collaboration with software engineers when putting models into
production, as well as the growing prevalence of deep learning in sports analytics. The growing
importance of Bayesian modeling in sports has teams turning to Python implementations such as
PyMC and NumPyro. Our perception is that soccer analytics has always had a stronger Python
influence because of attention paid to the world’s game by computer scientists.
    However, other conversations with industry professionals suggest that R is very popular within
the NBA. The primary argument in favor of R is that novel statistical models authored by statisticians
are more often available in R implementations than in Python. For example, Python lacked a mature
implementation of generalized linear mixed-effects models for many years. Recent developments

                                                  21

in AI may change the importance, or lack thereof, of the particular language considered moving
forward.

4.8      Finding datasets, teaching materials or textbooks
Nearly a quarter of the survey respondents indicated that finding datasets was a challenge (23.7% of
respondents). There are a wide variety of open-source resources that educators can use to access
data across a variety of sports, such as the previously mentioned R packages in Table 7 and the
CRAN Task View on Sports Analytics [Baumer et al., 2026]. The “SportsDataverse” initiative also
includes a variety of packages in both R and Python for accessing publicly available sports data
[Gilani, 2026].
    The National Science Foundation–funded Sports Content for Outreach, Research, and Education
(SCORE) Network1 maintains a “Sports Data Repository”2 analogous to the UC Irvine Machine
Learning Repository. The SCORE Network Data Repository hosts datasets across a variety of
sports for use in statistics and data science education, and allows users to explore datasets by sport
in addition to statistics and data science topics. To help address the challenge regarding the lack of
existing teaching materials (26.3% of respondents), the SCORE Network also includes a repository
of peer-reviewed educational modules that are designed to teach one or more statistics or data
science concepts through real sports contexts and datasets. Currently, the SCORE Network modules
are more closely aligned with statistics or data science courses that use sports examples to teach
core methods in introductory courses.
    Existing textbooks generally fall into one of three categories:

   1. sport-specific treatments [Zuccolotto and Manisera, 2020, Eager and Erickson, 2023, Albert
      et al., 2024, Beggs, 2024]

   2. books organized by sport that introduce statistical methods in the context of each specific
      sport [Winston et al., 2022, Elmore and Urbaczewski, 2024]

   3. books that teach general statistics methods using sports data for illustration [Severini, 2020]

    Albert et al. [2017] is also a useful resource considered by the authors, but is nearly a decade old
and is not constructed as a textbook for classes, but rather a collection of relevant sports analytics
research vignettes. To help fill this gap, all three authors of this manuscript are actively working on
their own textbooks spanning undergraduate- to graduate-level sports analytics courses.

4.9      Rigor in the age of AI
Although AI was not specifically listed as a challenge in our survey, we believe it is necessary to
provide some commentary on handling the growing use of AI in designing and teaching a sports
analytics course. The use of AI has undoubtedly made it easier for students to produce front-facing
dashboards, applications, and reports which are essential for communicating with non-technical
audiences in sports. AI has also made it easier and faster to implement statistical techniques, ranging
   1
       https://scorenetwork.org/
   2
       https://data.scorenetwork.org/



                                                  22

in complexity from the computation of summary statistics to the fitting of machine learning models.
But productivity may not reflect understanding.
    In response to this, the authors endorse placing a greater emphasis on teaching rigorous modeling,
by which we mean the foundations and underpinnings of methodology rather than the execution
of code. As an example, our focus should not be on teaching code to fit XGBoost models [Chen
and Guestrin, 2016] but rather on the methodological underpinnings of gradient boosted trees for
students to understand when and why they may or may not be appropriate for a particular problem.
This should help place greater emphasis on the questions of interest and reinforce careful critical
thinking about appropriate approaches when tackling new problems. Powers and Yurko [2026]
illustrates the importance of such statistical thinking when working with newly released bat-tracking
data in baseball. At a surface level, the raw data would indicate that swinging faster and longer
was associated with better contact, but this ignored understanding how the data were generated and
relevant confounding that can affect reported conclusions.
    A shift toward greater rigor should impact concepts taught in sports analytics courses. For
example, the Elo rating system is very popular in online sports analytics discourse and in our survey
(see Figure 6), owing in part to the simplicity of the algorithm. Understanding the precise mechanics
of the Elo rating system requires no prior knowledge of introductory statistics or probability [Yurko,
2025]. However, this reflects theoretical shortcomings of the algorithm in that it has no explicit
estimand, and its underlying assumptions are unclear. Statisticians teaching sports analytics have
the opportunity to communicate how better-motivated approaches, such as the Bradley-Terry model,
yield tangibly better results. The authors would welcome this influence on sports analytics discourse.



5    Discussion
Sports analytics is a growing field with an increasing number of professional and collegiate sports
teams, sports technology vendors, and media organizations hiring individuals with appropriate
skill-sets. This has led to the rise of sports analytics courses and degree programs to meet this need.
However, the literature on sports analytics pedagogy has been limited. To give guidance on teaching
sports analytics, we have made three contributions.
    First, we provided an overview of sports analytics as a discipline for educators. We show that
sports analytics has a deep history within the field of statistics, from early operations research on
baseball and football strategy, to shrinkage estimation of batting averages, to modern player-tracking
data that increasingly draws on artificial intelligence and machine learning methods. We also argued
that sports analytics is more than applied statistics with sports as the application domain. Central to
this discipline are asking good research questions that support decision-making and communicating
results to audiences from very different backgrounds.
    Second, we conducted a survey of sports analytics instructors and characterized the current
landscape of courses. Our survey of 38 sports analytics courses across 31 schools indicates that
sports analytics education is growing rapidly, but there are many challenges and differences across
courses. About a third of courses have been offered for only a year, highlighting how new the field
is. We recognize that there are limitations to our survey. First, there are likely more sports analytics
courses that are taught in colleges and universities that are not captured by our survey. We relied on
known contacts, snowball-sampling, and statistics-focused email lists, which may bias the reporting


                                                  23

of our results from a more general sports analytics education. The three authors of this manuscript
are all trained statisticians with contacts that represent the field of statistics and data science more
so than other areas such as computer science or kinesiology. This likely explains, for example, the
strong preference for R over Python among respondents. Additionally, there are aspects of course
design, such as the ordering of topics and how individual topics are taught, that our survey did not
cover. As the number of sports analytics courses grows, we will continue to maintain and take
submissions by instructors who wish to share their materials publicly on our sports analytics course
catalog (https://ryurko.github.io/sports-analytics-pedagogy/).
     Third, we provided recommendations for the challenges faced by instructors in our survey
based on our personal experiences as sports analytics educators. These included strategies for
handling students’ varying levels of technical background, engaging both sports-first and statistics-
first students, keeping content up to date, building collaborations with athletics, designing fair
assessments and group projects, and finding datasets and teaching materials.
     Looking ahead, we expect sports analytics education to face a growing gap between what
is taught in the classroom and what is practiced in industry. Spatio-temporal tracking data and,
more recently, skeletal pose data are at the forefront of the field, yet these topics were among the
least covered in our survey, which is unsurprising given that most courses have only introductory
prerequisites. As these data become more widely available, instructors will need to decide how much
of this advanced material to incorporate and at what level. We see an opportunity for advanced and
graduate-level sports analytics courses that build on the foundational topics, such as win probability,
expected value of game states, and player evaluation, that are already widely taught. Relatedly, the
field’s growing use of Python, deep learning, and Bayesian modeling suggests that instructors may
need to revisit their choice of programming language and methods over time.
     We also expect generative AI to continue shaping how sports analytics is taught and assessed.
As discussed in Section 4, AI tools can now complete many standard homework problems, which
pushes instructors toward projects and in-class assessments that target higher-order skills. Sports
analytics may be well positioned for this shift, since the skills that distinguish strong sports analysts,
such as asking good questions, critically evaluating modeling choices, and communicating findings
to decision-makers, are those that are the hardest to outsource to AI.
     Finally, we emphasize that the value of sports analytics courses extends well beyond preparing
students for careers in sports. The majority of students who take these courses will not go on to
work in the sports industry, but the skills they develop, including working with messy real-world
data, building and evaluating models, thinking causally, and communicating results, transfer directly
to other fields. One of the greatest benefits of sports analytics is that it motivates students to learn
statistics. Many students find that the best way to learn a method is to apply it to a problem they
are passionate about, and for many students that problem is sports. In this way, sports analytics
can serve as a pathway into statistics and data science for students who might not otherwise pursue
these fields. And because of the importance of communication in sports analytics (see Section 2),
the field offers a fertile training ground for the verbal and written communication learning outcomes
recommended by the GAISE Report [Carver et al., 2016].
     As sports analytics courses and degree programs continue to grow, we believe the field would
benefit from its own GAISE-like guidelines for sports analytics curricula. This paper offers
a first step by characterizing the current landscape and sharing recommendations, but there is
an opportunity for leadership from educators and practitioners actively involved in this space
to establish shared learning outcomes and best practices. We hope this work encourages more

                                                   24

instructors to consider offering sports analytics courses at their own institutions.


References
Jim Albert. A baseball statistics course. Journal of Statistics Education, 10, 2002.

Jim Albert, Mark E Glickman, Tim B Swartz, and Ruud H Koning. Handbook of Statistical Methods
  and Analyses in Sports. CRC Press, 2017.

Jim Albert, Benjamin S Baumer, and Max Marchi. Analyzing Baseball Data with R. Chapman and
  Hall/CRC, 2024.

Jonathan Arsenault, Margaret Cunniff, Eric Tulsky, and James Richard Forbes. Spatial roles in
  hockey special teams. Journal of Quantitative Analysis in Sports, 20(3):235–250, 2024. doi:
  10.1515/jqas-2023-0019.

Bradley J Baker. Teaching information synthesis using the National Football League draft. Sport
  Management Education Journal, 17(1):79–82, 2023. doi: 10.1123/smej.2022-0016.

Reneta P Barneva and Valentin E Brimkov. Teaching data analytics to sport management majors: A
  practical approach. In International Workshop on Learning Technology for Education in Cloud,
  pages 408–417. Springer, 2019.

Benjamin S Baumer, Gregory J Matthews, and Quang Nguyen. Big ideas in sports analytics and
  statistical tools for their investigation. Wiley Interdisciplinary Reviews: Computational Statistics,
 15(6):e1612, 2023.

Benjamin S Baumer, Quang Nguyen, and Gregory J Matthews. CRAN Task View: Sports Analytics.
  2026. URL https://cran.r-project.org/web/views/SportsAnalytics.html.

Clive Beggs. Soccer Analytics: An Introduction Using R. CRC Press, 2024.

Scott M Berry, C Shane Reese, and Patrick D Larkey. Bridging different eras in sports. Journal of
  the American Statistical Association, 94(447):661–676, 1999.

Benjamin S Bloom, Max D Engelhart, Edward J Furst, Walker H Hill, David R Krathwohl, et al.
  Handbook I: Cognitive Domain. New York: David McKay, pages 483–498, 1956.

Ralph Allan Bradley and Milton E Terry. Rank analysis of incomplete block designs: I. The method
  of paired comparisons. Biometrika, 39(3/4):324–345, 1952.

Zach Branson, Monica Paz Parra, and Ronald Yurko. The landscape of college-level data visualiza-
  tion courses, and the benefits of incorporating statistical thinking. Journal of Statistics and Data
  Science Education, (just-accepted):1–25, 2025.

Mark Broadie. Assessing golfer performance on the PGA TOUR. Interfaces, 42(2):146–165, 2012.
 doi: 10.1287/inte.1120.0626.



                                                  25

Robert Carver, Michelle Everson, John Gabrosek, Nicholas Horton, Robin Lock, Megan Mocko,
  Allan Rossman, Ginger Holmes Roswell, Paul Velleman, and Jeffrey Witmer. Guidelines for
  Assessment and Instruction in Statistics Education (GAISE) College Report 2016. 2016.

Martí Casals, Daniel Fernández, Lore Zumeta-Olaskoaga, Arnau Sánchez, and Paola Zuccolotto.
 Reporting of generalized linear mixed models (GLMM) in sports sciences: A scoping review.
 Journal of Sports Analytics, 11:22150218251384557, 2025. doi: 10.1177/22150218251384557.

Daniel Cervone, Alex D’Amour, Luke Bornn, and Kirk Goldsberry. A multiresolution stochastic
  process model for predicting basketball possession outcomes. Journal of the American Statistical
 Association, 111(514):585–599, 2016. doi: 10.1080/01621459.2016.1141685.

Tianqi Chen and Carlos Guestrin. XGBoost: A scalable tree boosting system. In Proceedings of
  the 22nd acm sigkdd international conference on knowledge discovery and data mining, pages
  785–794, 2016. doi: 10.1145/2939672.2939785.

Sara Colando and Johanna Hardin. Philosophy within data science ethics courses. Journal of
  Statistics and Data Science Education, 32(4):361–373, 2024. doi: 10.1080/26939169.2024.
  2394542.

Bradley Congelio. Integrating a practical sport analytics course into sport management education.
  The COSMA Journal, 1(1):7, 2024. doi: 10.25035/cosma.01.01.07.

Tom Decroos, Lotte Bransen, Jan Van Haaren, and Jesse Davis. Actions Speak Louder than
  Goals: Valuing player actions in soccer. In Proceedings of the 25th ACM SIGKDD International
  Conference on Knowledge Discovery & Data Mining, pages 1851–1861, 2019. doi: 10.1145/
  3292500.3330758.

Mark J Dixon and Stuart G Coles. Modelling association football scores and inefficiencies in the
 football betting market. Journal of the Royal Statistical Society Series C, 46(2):265–280, 1997.
 doi: 10.1111/1467-9876.00065.

Mine Dogucu and Jingchen Hu. The current state of undergraduate bayesian education and
 recommendations for the future. The American Statistician, 76(4):405–413, 2022. doi: 10.1080/
 00031305.2022.2089232.

Eric A Eager and Richard A Erickson. Football Analytics with Python & R: Learning data science
  through the lens of sports. " O’Reilly Media, Inc.", 2023.

Bradley Efron and Carl Morris. Data analysis using Stein’s estimator and its generalizations. Journal
  of the American Statistical Association, 70(350):311–319, 1975. doi: 10.1080/01621459.1975.
  10479864.

Bradley Efron and Carl Morris. Stein’s paradox in statistics. Scientific American, 236(5):119–127,
  1977.

Ryan Elmore and Andrew Urbaczewski. Introduction to Sports Analytics Using R. Prospect Press,
  Burlington, VT, 1.0 edition, 2024. ISBN 978-1-958303-07-8.


                                                26

Arpad E. Elo. The Rating of Chessplayers, Past and Present. Arco, New York, 1978.

Javier Fernandez and Luke Bornn. Wide Open Spaces: A statistical technique for measuring space
  creation in professional soccer. In Sloan Sports Analytics Conference, 2018.

Javier Fernández, Luke Bornn, and Dan Cervone. A framework for the fine-grained evaluation
  of the instantaneous expected value of soccer possessions. Machine Learning, 110:1389–1427,
  2021. doi: 10.1007/s10994-021-05989-6.

Scott Freeman, Sarah L Eddy, Miles McDonough, Michelle K Smith, Nnadozie Okoroafor, Hannah
  Jordt, and Mary Pat Wenderoth. Active learning increases student performance in science,
  engineering, and mathematics. Proceedings of the National Academy of Sciences, 111(23):
  8410–8415, 2014. doi: 10.1073/pnas.1319030111.

Saiem Gilani. sportsdataverse: The set of R packages for sports data, 2026. URL https://r.
  sportsdataverse.org. R package version 0.3.0.

Mark E Glickman. Parameter estimation in large dynamic paired comparison experiments. Journal
 of the Royal Statistical Society Series C, 48(3):377–394, 1999. doi: 10.1111/1467-9876.00159.

Joshua Shanheng Havstad. An investigation into teaching sports analytics. Master’s thesis, California
  Polytechnic State University, 2024.

Bill James. The Bill James Historical Baseball Abstract. Villard, New York, NY, 1985. ISBN
  0-394-53713-0.

Stephanie A Kovalchik. Player tracking data in sports. Annual Review of Statistics and Its
  Application, 10:677–697, 2023. doi: 10.1146/annurev-statistics-033021-110117.

Michael Lewis. Moneyball: The Art of Winning an Unfair Game. W. W. Norton & Company, New
 York, NY, 2004.

George R Lindsey. Statistical data useful for the operation of a baseball team. Operations Research,
  7(2):197–207, 1959. doi: 10.1287/opre.7.2.197.

George R Lindsey. An investigation of strategies in baseball. Operations Research, 11(4):477–501,
 1963. doi: 10.1287/opre.11.4.477.

Michael Lopez, Thompson Bliss, Ally Blake, Paul Mooney, and Addison Howard. NFL Big Data
 Bowl 2025, 2024. URL https://kaggle.com/competitions/nfl-big-data-bowl-2025.

Charles M Mottley. The application of operations-research methods to athletic games. Journal of
  the Operations Research Society of America, 2(3):335–338, 1954. doi: 10.1287/opre.2.3.335.

Mike Pesca.    The man who made baseball’s box score a hit.           NPR Morn-
 ing Edition, July 2009.    URL https://www.npr.org/2009/07/30/106891539/
 the-man-who-made-baseballs-box-score-a-hit. Accessed: June 19, 2026.




                                                 27

Nathan David Pifer, Angela Lumpkin, and Thomas Henry. Applications of data literacy to course
  design in sport performance analytics. Sport Management Education Journal, 17(2):144–157,
  2023. doi: 10.1123/smej.2022-0054.

Scott Powers. Field of Dreams, 2026. URL https://saberpowers.com/jobs/.

Scott Powers and Ronald Yurko. Swinging, Fast and Slow: Interpreting variation in baseball swing
  tracking metrics. The American Statistician, 80(4):535–549, 2026. doi: 10.1080/00031305.2026.
  2633338.

Charles Reep and Bernard Benjamin. Skill and chance in association football. Journal of the Royal
  Statistical Society Series A, 131(4):581–585, 1968. doi: 10.2307/2343726.

Thomas A Severini. Analytic Methods in Sports: Using mathematics and statistics to understand
  data from baseball, football, basketball, and other sports. Chapman and Hall/CRC, 2020.

Nurfadhlina Mohd Sharef, Aida Mustapha, Muhammad Bin Nor Azmi, and Rosdiadee Nordin.
 Basketball players performance analytic as experiential learning approach in teaching under-
 graduate data science course. In 2020 International Conference on Advancement in Data
 Science, E-learning and Information Systems (ICADEIS), pages 1–7. IEEE, 2020. doi:
 10.1109/ICADEIS49811.2020.9277009.

Philippa Swartz, Mike Grosskopf, Derek Bingham, and Tim B Swartz. The quality of pitches
  in Major League Baseball. The American Statistician, 71(2):148–154, 2017. doi: 10.1080/
  00031305.2016.1264313.

Erica Thompson. Escape from Model Land: How Mathematical Models Can Lead Us Astray and
  What We Can Do about It. Basic Books, New York, NY, 2022. ISBN 9781541600980.

Liz A Wanless and Michael Naraine. Sport analytics education for future executives, managers,
  and nontechnical personnel. Sport Management Education Journal, 15(1):34–40, 2021. doi:
  10.1123/smej.2019-0070.

Samuel Wathen and Nicholas D Rhew. Using real-life Major League Baseball data in an introductory
  statistics course. Decision Sciences Journal of Innovative Education, 17(3):194–213, 2019. doi:
  10.1111/dsji.12185.

Wayne L Winston, Scott Nestler, and Konstantinos Pelechrinis. Mathletics: How gamblers, man-
 agers, and fans use mathematics in sports. Princeton University Press, 2022.

Abraham J. Wyner. The Patriots’ opponents can’t kick! Scandal or good football?, 2026. URL
 https://wsb.wharton.upenn.edu/the-patriots-opponents-cant-kick/.

Ron Yurko. Introduction to Elo ratings. The SCORE Network, 2025. doi: 10.17605/OSF.IO/DHUQ2.

Ronald Yurko, Francesca Matano, Lee F Richardson, Nicholas Granered, Taylor Pospisil, Konstanti-
  nos Pelechrinis, and Samuel L Ventura. Going Deep: Models for continuous-time within-play
  valuation of game outcomes in American football with tracking data. Journal of Quantitative
  Analysis in Sports, 16(2):163–182, 2020. doi: 10.1515/jqas-2019-0056.

                                               28

Tingting Zhao and Guangyu Zhu. Enhancing machine learning education in business schools
  through experiential learning in sports analytics: A case study approach. Developments in
  Business Simulation and Experiential Learning, 52, 2025. URL https://absel-ojs-ttu.tdl.
  org/absel/en/article/view/3439.

Paola Zuccolotto and Marica Manisera. Basketball Data Science: With Applications in R. CRC
  Press, 2020.




                                           29

