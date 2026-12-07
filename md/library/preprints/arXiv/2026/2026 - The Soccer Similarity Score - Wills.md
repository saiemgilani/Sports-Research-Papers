<!-- source: library/preprints/arXiv/2026/2026 - The Soccer Similarity Score - Wills.pdf -->
<!-- item: https://arxiv.org/abs/2612.06465 -->
<!-- authors: Jackson Wills -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-07; equations, tables and figures are NOT preserved - consult the PDF for those -->

# The Soccer Similarity Score

                                                                                    The Soccer Similarity Score
                                                                                                   Jackson Wills


                                                                                                       Abstract
arXiv:2612.06465v1 [physics.soc-ph] 3 Dec 2026




                                                       The Soccer Similarity Score is a metric developed to quantify similarity between the statistical profiles of
                                                       Premier League teams across individual seasons from 2000–2025. Analysis of soccer data can be difficult
                                                       because the fluid nature of the sport creates substantial correlation between many tracked variables.
                                                       To account for the relationships between these statistics, the Soccer Similarity Score uses Mahalanobis
                                                       distance implemented through a data whitening transformation before distances between team profiles
                                                       are calculated. This paper examines the development of the Soccer Similarity Score, including data
                                                       collection, the theory surrounding Mahalanobis distance and whitening, and analysis conducted using R
                                                       and a Shiny app. The results show that the whitening transformation successfully removed covariance
                                                       from the transformed variables, although limitations in the available data mean that the resulting Score
                                                       should be interpreted as a measure of statistical-profile similarity rather than a complete measure of
                                                       team quality or playing style.


                                                 1    Introduction
                                                 Known as “The Beautiful Game” among its enjoyers, soccer (or football to those outside the United States)
                                                 provides fans and players all over the world with near unending entertainment. The sport as we know it today
                                                 was formalized in 1863 in England with the formation of the FA, or Football Association [1]. Since then, it has
                                                 grown to include around 265 million players worldwide [2], while FIFA estimates that football has roughly 5
                                                 billion fans globally [3]. Statistical analysis of the sport is also growing more popular, with sites like Football
                                                 Reference providing statistics for fans and teams alike to consume. With all of this information available, it
                                                 becomes possible to ask many questions of the sport and its intricacies. This project was originally motivated
                                                 by an important question among soccer fans: Which teams have the most similar playing styles to each other?
                                                 As discussed in the following section, limitations in the available data eventually required this question to
                                                 be narrowed. The final Soccer Similarity Score now asks a related but more defensible question: Which
                                                 Premier League teams across the available 25 seasons have the most similar statistical profiles? Throughout
                                                 this paper, a team’s statistical profile refers to the collection of tracked statistics describing that team during
                                                 a particular season.
                                                     The paper is organized as follows: In the Data Availability and Project Scope section, we discuss a
                                                 significant change to data source that occurred after the development of the idea for the Soccer Similarity
                                                 Score, and its effects on the quality and interpretation of the metric. In the Data Collection section, we
                                                 discuss the process of collecting the dataset after the change mentioned in the Data Availability and Project
                                                 Scope Section. In the Data Pruning section, we discuss necessary cleanup for the dataset to prepare it
                                                 for its eventual analysis. In the Theoretical Framework section, we discuss the requirements for an ideal
                                                 Soccer Similarity Score metric, and the general methods used to obtain the metric found in this paper.
                                                 In the Mahalanobis Distance and Whitening section, the theory behind the decorrelation of the dataset is
                                                 discussed, and necessary changes to the dataset for this process are highlighted. In the Shiny App Analysis
                                                 and Discussion section, the results of the project are shown, using R and the R Shiny app developed to
                                                 help visualize the dataset. Finally, in the Conclusion and Future Work section, the overall interpretation
                                                 and validity of the Soccer Similarity Score in its current state is discussed, along with potential ideas for
                                                 improving the Score.




                                                                                                            1
2    Data Availability and Project Scope
At the time this project was proposed, the intended dataset was going to be sourced from Football Reference
(FBref.com), one of the most comprehensive soccer statistics websites available [4]. By this point, FBref was
well known for having many advanced statistics available for free and very little anti-bot or anti-scraping
countermeasures. However, in early 2026, Stats Perform, the company behind Opta, terminated its data
agreement with FBref. This resulted in the removal of many advanced statistics such as expected goals,
defensive pressures, and time of possession [5]. The original goal of this project was to quantify not just
statistical similarity, but play style similarity. However, the statistics required to create a metric measuring
play style similarity were unattainable for the scope of this project after the contract termination, and so the
interpretation of the Score was narrowed to just overall statistical similarity instead of play style similarity.
It should be noted, however, that the dataset used did allow for a longer temporal analysis, as the more
basic variables collected have been tracked since prior to 2000. Newer, more advanced variables have only
been tracked for a few years in top leagues, and they require equipment that not all leagues have should one
want to expand this project by looking at other leagues.


3    Data Collection
The first item required to begin this project is its dataset. Even with the limitations caused by FBref’s
recent loss of Opta-supplied advanced data, FBref still contains large amounts of team-wide data across
many years on its site. The most well-documented league on the site is the English Premier League, and
so it was decided that examining previous years of the Premier League would provide enough data for this
project.
    To store the data, FBref contains many tables that one can examine when passing through the site. In
the case of each year of the Premier League, these tables contain information relating to the performance of
each team in general, and against each other team in the league. Basic statistics such as wins, losses, goals,
assists, and many others are tracked, giving a wide but admittedly surface-level window into each team’s
performance during that year. The important thing to note is that many of these statistics, while basic, were
tracked every year for decades, meaning that it would be possible to build a profile for a team that spans all
of its years in the Premier League.
    With this information, the next step is to obtain this data and add it to a data frame within R. At first,
a script was written to try and scrape each year and add it nicely to a Comma Separated Values file, or a
CSV file. However, FBref had recently increased its anti-bot security measures, and all attempts at scraping
the website encountered an error. There was still another method that could work, however, which was to
save the website as an HTML file and write a script that parses the HTML files offline. This method worked,
and allowed for the data tables from 2000–2025 to be added to CSV file and merged into one larger data
frame post-pruning.


4    Data Pruning
With the data now all in separate CSV files for each table, there was still much to be done to clean the data
before analysis could begin. The first problem was that not every statistic had been tracked for all of the 25
years that were collected. For example, the variable “crosses”, which describes the number of balls kicked
across the face of the opponent’s goal, was only tracked after the 2015/16 season. To combat this, the data
collection script took each individual table year to year and appended it to the previous year’s iteration,
meaning if the table no longer contained values due to a stoppage of stat-tracking, the entry space was left
empty. Once the tables were combined, any statistic that had empty spaces and was therefore not tracked all
the way back until 2000 was removed. Similarly, columns that had a character format instead of a numerical
format, such as team name and year, were removed.
     Once all of the non-usable variables were removed, all of the CSV files were combined into one final CSV
file that would be transported into R to create the data frame. This CSV file contained five hundred rows,
one for each of the teams in the Premier League during a specific season, then repeated 25 times for the
number of seasons in the dataset, as well as 40 variables that were tracked for all 25 years. A few additional


                                                       2
steps were taken to prune repeat variables once the data frame was compiled, as certain tables from FBref
contained the same statistic across multiple tables. A quick check was performed to ensure that columns
that contained the exact same information were removed to prevent redundancy. With this data frame,
analysis could feasibly begin to be performed, but as seen in following sections, additional pruning will still
be needed to achieve the purposes of this project. A brief overview of the data frame can be seen below:

      Gk clean sheets...2    Gk clean sheets pct...3     Gk goals against...4    Gk goals against per90...5     ···
 1                     13                        34.2                      34                           0.89    ···
 2                      9                        23.7                      51                           1.34    ···
 3                      9                        23.7                      46                           1.21    ···
 4                      8                        21.1                      57                           1.50    ···
 5                      8                        21.1                      59                           1.55    ···
 6                     11                        28.9                      43                           1.13    ···
 7                     11                        28.9                      51                           1.34    ···
 8                     12                        31.6                      44                           1.16    ···
 9                      5                        13.2                      54                           1.42    ···
 ..                     ..                          ..                      ..                             ..   ..
  .                      .                           .                       .                              .      .

Table 1: Excerpt of the df final numeric data frame. Ellipses indicate that additional observations and
variables are omitted.



5     Theoretical Framework
With the dataset finally complete, it is now time to discuss the creation of the Soccer Similarity Score itself.
To begin this process, we must first define what we hope the Score will do. Ideally, the Soccer Similarity
Score will be able to take an input of a Premier League team’s statistical profile and compare it to the
statistical profile of another team. We would then want to repeat this process for all possible combinations
of teams. Once this is complete, comparisons of the scores yielded by this process can be performed to
contextualize the level of similarity or dissimilarity between any two teams in the dataset.
    To apply this to our specific dataset, we can now see why the pruning was necessary. Post-pruning,
the nature of the dataset is such that in each season, each team in the Premier League that season had
their performances across all variables tracked and stored. This means that for all teams in the dataset,
one could pick a team’s performance in one variable and compare it to another team’s performance in that
same variable. An example would be to take the shots on target for 2024/25 Tottenham, and compare it to
the shots on target of 2004/05 Middlesbrough. Accounting for the differences in scale across the variables,
one could repeat this process for all of the variables tracked, and obtain an overall measure of similarity
for 2024/25 Tottenham and 2004/05 Middlesbrough. This similarity measure would then only need to be
compared to the same measure performed on different combinations of teams to obtain the level of similarity
between the two teams.
    A mathematical method is available that can perform this process almost exactly as described. First,
we will refer to one team’s statistical profile during one particular season as a team-season. We can then
represent each team-season as a vector, which in this scenario is an ordered list of the team’s values for
each of the variables tracked. Each entry represents the team’s performance for one variable, and these
entries are kept separate from each other. For the Euclidean-distance baseline, we account for the different
scales of each variable by standardizing them using the z-score, which subtracts a variable’s mean from each
observation and divides the result by that variable’s standard deviation. This transformation gives each
standardized variable a mean of 0 and a standard deviation of 1, so variables with larger numerical spreads,
such as Passes Per Game, do not influence the Euclidean-distance calculation more heavily simply because
of their scale. This standardization is used specifically for the Euclidean-distance calculation. The whitening
procedure described later is instead applied to the final variables on their original, non-standardized scales,
since whitening accounts for the scale of the variables as part of the transformation itself.
    It is important to note that this transformation does make the scales of the variables comparable, but it
does not remove the relationship between variables which will be important later in the analysis. Once this
process is complete, each team can be given a vector with n entries, where n is the number of variables in


                                                          3
our dataset. Since these vectors have n entries, we say they are n-dimensional. This is important, because
our method of finding the distance between these vectors will at first be to find their Euclidean distance, and
this process requires both vectors being of the same dimension. Below is an example of finding the Euclidean
distance between two 2-dimensional vectors:




                                 Figure 1: Two vectors in 2-dimensional space

    To find their Euclidean distance from each other, we subtract the x entry of v̂, which is 1, from the x
entry of û, which is 3. We then square this value, and do the same for the y entry of both vectors. Note that
in this case, the y entry of û is 2, while the y entry of v̂ is 4, so this number is negative. We don’t wish for
negative coordinate differences to contribute negatively to the distance, so we square the values so all values
contribute positively. We then add these two squared results together, and finally take the square root of
this number to find the distance between the two vectors.
    For this project, however, the vectors we will be dealing with will be in much higher dimensions. With
this many dimensions, we lose the visual intuition built in the example above, but thankfully the Euclidean
distance formula generalizes intuitively to higher dimensions. To find the distance between two n-dimensional
vectors assigned to Team A and Team B in our dataset, respectively, the formula is given by:
                                      p
                                D = (a1 − b1 )2 + (a2 − b2 )2 + · · · + (an − bn )2 .

    where (a1 , . . . an ) are entries from the vector assigned to Team A and (b1 , . . . bn ) are entries from the
vector assigned to Team B. Once this is complete, a score could be assigned based on how large or small this
distance is compared to the rest of the distances obtained by this process with all of the other teams.
    Unfortunately, it is here that we run into one of the largest difficulties presented when analyzing soccer
data: many variables are correlated with each other, meaning that changes in one variable tend to be
associated with changes in another. In this project, we are specifically interested in linear correlation, which
describes the direction and strength of a linear relationship between two variables. This can be seen quickly
by considering shots and shots on target, with it being relatively obvious that a team that takes more shots
tends to put more shots on the target. However, given how fluid soccer is as a sport, correlations extend far
beyond more obvious relations like the one mentioned. For instance, the table below shows some correlation
coefficients for the shots on target variable to other variables in the dataset.




                                                        4
                                                           Shots on Target
                                     GK Clean Sheets          0.56252100
                                        Clean Sheet %         0.56255263
                                        Goals Allowed        -0.61390896
                                  Goals Allowed Per 90       -0.61524535
                                            GK Losses        -0.70150689

                 Table 2: Correlation values for Shots on Target with goalkeeping variables

    The correlation coefficient used here can take on any value from -1 to 1, with the sign of the coefficient
indicating the direction of the relationship. For example, a positive coefficient for GK Clean Sheets and
Shots on Target signifies that teams that keep more clean sheets tend to also record more shots on target.
On the other hand, when considering GK Losses with a negative coefficient, this highlights that teams that
record more goalkeeper losses also tend to record fewer shots on target. The absolute value of the correlation
coefficient helps to describe the strength of the relationship shown. An absolute value close to 0 indicates
very weak relationships, while an absolute value close to 1 indicates very strong relationships. Since the
absolute value of the coefficients in the table ranges from approximately 0.5 to 0.7, we can conclude that all
of the variables have moderate to strong linear relationships with the variable Shots on Target.
    When examining the table, it may have been reasonable to expect that these variables sharing a notable
relationship with Shots on Target would have been offensive. Variables such as Crosses or Passes in the
Opponent’s Half would likely have come to mind, not Goalkeeper Clean sheets or Goalkeeper losses. The
values shown in the table demonstrate that the relationships between variables in the dataset go beyond
obvious pairings of statistics. Because many aspects of a team’s performance are related to each other,
even variables describing different aspects of team performance can still contain substantial overlapping
information.
    This realization is very important because the ordinary Euclidean distance formula does not account for
the correlations among the variables used in the calculation. The formula does not adjust the contribution
of one variable based on its relationship with the other variables. This leads to a situation similar to double
counting, where due to the variables explaining some of the same information, that information is accounted
for more than once in the calculation itself. If we wish to reduce this effect and obtain a Similarity Score that
accounts for these relationships, we must then use a distance measure that takes the relationships between
the variables into account.


6    Mahalanobis Distance and Whitening
One solution to this problem is to use the method of Mahalanobis distance. The Mahalanobis distance
between two vectors can be thought of as the Euclidean distance after performing a process called whitening.
The whitening of a dataset allows us to take a dataset made up of vectors of random variables (exactly
the form of our dataset) and transform them so that they have variance 1 and are uncorrelated with one
another. The transformed data can then be thought of as existing in a whitened space, where the correlations
present in the original data have been removed. Within this whitened space, ordinary Euclidean distance
can be used to compare two vectors without the relationships between the original variables causing the
same overlapping information to be counted multiple times[6].
   Shown below is a short visual example of how whitening would work on two correlated variables:




                                                       5
Figure 2: Two-dimensional visual representation of why Mahalanobis distance is preferable when considering
correlated variables

    Within this figure, we have the profiles of three teams, Team A, B, and C measured across the hypothetical
variables “Shots per game” and “Goals per game”. We can observe a correlation between shots per game
and goals per game, with higher shots per game generally being associated with higher goals per game. If
we were to take the regular Euclidean distance between Team A and B as well as the distance between
Team A and C, we would observe that their distance is about the same. However, Team C deviates from
the observed relationship, scoring fewer goals per game than other teams that take similar amounts of shots,
while Team B is much more in line with the observed relationship in the data. This illustrates a limitation
of ordinary Euclidean distance in this situation, as we would not generally conclude that Team B and Team
C are equally similar based on these results, but the regular Euclidean formula output that they are both of
equal similarity to Team A.
    However, when observing the whitened space, we see that the scatterplot no longer contains the same
obvious correlational pattern. We also see that the relative distances between the teams have changed.
Team B remains relatively close to Team A because much of their difference follows a direction in which the
original data naturally varied. Team C, on the other hand, differs from Team A in a direction where the
original data contained much less variation, causing that difference to receive more weight after whitening.
This demonstrates how Mahalanobis distance accounts for the relationship structure of the data rather than
treating all directions of variation equally, and it will allow us to generate a Similarity Score that better
accounts for relationships among the variables [7].
    Now that we have a conceptual understanding of how Mahalanobis distance and data whitening will help
us, we can begin finding the Mahalanobis distance by whitening our dataset. The next step is to determine
whether the covariance matrix can be inverted reliably enough for whitening. Whitening requires a set
of observations of the same variables, which our team-season vectors provide, and an invertible covariance
matrix, meaning a covariance matrix for which an inverse exists [7]. The covariance matrix is a way to store
all of the covariance values for the variables in our dataset, where the covariance of two variables describes
whether and how they tend to vary together. Covariance differs from correlation, however, since covariance
retains the scale and units of the original variables, while correlation has been standardized to a unitless value
between −1 and 1. The result of this difference is that the magnitudes of covariance values are less useful for
comparing the strength of relationships between variables not measured on the same scale, as is the case in
our dataset. It is also worth noting that throughout this section, the covariance matrices are calculated from
the variables on their original, non-standardized scales. The z-score standardization described earlier is used
only for the Euclidean-distance baseline. Given that we have n-dimensional vectors, the covariance matrix
has dimension n×n, making it a square matrix. Being square is necessary, but not sufficient, for invertibility.
A square matrix is invertible if and only if its columns are linearly independent. This can be checked using
the determinant, a single numerical value associated with a square matrix: a non-zero determinant indicates
that the matrix is invertible, while a determinant of 0 means the matrix is singular, or non-invertible [8].
    Unfortunately, when computing the determinant of our covariance matrix we find the output to be


                                                        6
≈ 10−100 . While this number is not 0, so matrix inversion is mathematically possible, the determinant
being so close to 0 sends warning signs that our matrix may be nearly singular. Nearly singular matrices
present serious problems for whitening, since small amounts of numerical error can become magnified during
whitening if the matrix is near singularity, as we will see in future sections. To get more information on
what might be wrong, we can examine the eigenvectors and eigenvalues of our covariance matrix. Within
our covariance matrix, the eigenvectors describe the principal directions in which the data varies, and the
eigenvalues describe the amount of variance in that direction. Since this matrix is 40×40, it has 40 eigenvector
directions. We want this information, however, because there is an important result that all of the eigenvalues
of a matrix multiplied together yield the determinant. Since our determinant is extremely close to zero, this
gives us reason to investigate the eigenvalues to see if one or more of them are extremely small. Examining
the eigenvalues of the covariance matrix, we can see that this is indeed the case:




                           Figure 3: The 40 eigenvalues of the covariance matrix

    A very small eigenvalue tells us that there is very little variation in its corresponding direction in the
data. In practice, this can indicate that some of our variables contain very similar or nearly redundant
information. [9]
    When a matrix has eigenvalues that span a large range, such as our current covariance matrix, we call
the matrix ill-conditioned. A severely ill-conditioned matrix can cause problems for data whitening because
small errors or noise may be greatly magnified during the transformation. One way to check the conditioning
of our matrix is through its condition number. For our purposes, the condition number is
                                                           λmax
                                                κ(A) =          ,
                                                           λmin
where λmax is the largest eigenvalue of our matrix and λmin is the smallest eigenvalue. [10]
    As this number approaches 1, the matrix becomes better conditioned and less sensitive to small numerical
errors [11]. Because this condition number is calculated from a covariance matrix of variables on their orig-
inal scales, standardizing the variables beforehand could change the eigenvalues and therefore the resulting
condition number.
    Evaluating the condition number of our 40×40 covariance matrix using the eigenvalues shown in Figure 3
    we obtain

                                                 κ(A) ≈ 1017 .
R uses double-precision floating-point arithmetic, which provides roughly 15–16 significant digits of numerical
precision. One way to describe the scale of this precision is through machine epsilon, the difference between
1 and the next representable number greater than 1. For R’s double-precision arithmetic, machine epsilon
is approximately
                                            ϵmachine ≈ 2.2 × 10−16 .
[12]
    Given this level of numerical precision and a condition number of approximately 1017 , even extremely
small numerical errors may be greatly amplified in computations involving our covariance matrix. [11]
    This makes the results of a direct whitening transformation potentially unreliable. Our current covariance
matrix is therefore far too ill-conditioned to comfortably continue with the whitening process, so we must
first find a way to reduce its condition number.
    Given the presence of small eigenvalues as shown in Figure 3, a viable solution was to attempt to remove
variables that had too much redundant information. To determine which variables might be contributing
to the poor conditioning of the covariance matrix, we first examined the correlations between the variables.


                                                       7
Variables with an absolute correlation of approximately 0.99 or greater were treated as potentially redundant,
since they contained extremely similar linear information. From these highly correlated groups, variables were
removed and the condition number of the resulting covariance matrix was recalculated. If removing a variable
substantially decreased the condition number, this provided evidence that the variable was contributing
redundant information and making the matrix more poorly conditioned. This process was repeated until the
covariance matrix reached a much more manageable condition number.
    After the first round of variable pruning, the covariance matrix’s condition number had been reduced
to ≈ 330,000, an improvement of around 11 orders of magnitude. However, a condition number this large
could still amplify some numerical error, and so the option of further pruning was explored. Using the same
process with a slightly lower absolute correlation screen of .90, an additional 7 variables were removed and
the condition number was dropped to ≈ 7, 500.
    With only 14 variables, we now approach the point where eigenvalues are becoming reasonably large,
indicating that removing extra data would not only be removing significant amounts of non-redundant
information, but would also be providing diminishing returns in terms of shrinking the condition number.
The remaining variables are shown in the figure below:

               Variable                               Variable
               Goalkeeper Clean Sheet %               Fouls
               Goalkeeper Save %                      Total Players Used
               Goalkeeper Saves                       Average Age
               Goalkeeper Shots On Target Faced       Total Substitutions Throughout Season
               Goalkeeper Ties                        Minutes Per Substitution
               Goalkeepers Used                       Penalties Attempted
               Yellow Cards                           Shots on Target Per Game

                               Table 3: Variables included in the final dataset

    A quick discussion of these final variables is warranted before continuing the discussion of the whitening
process. There are a few limitations worth noting about the final variable selection, with the first being that
goalkeeper statistics represent a large portion of the remaining variables. Similarly, while providing inter-
esting information about a team, some of the retained variables may represent broader team characteristics
rather than describing on-field performance, such as Average Age in comparison to Shots on Target Per
Game. It is important to note, however, that these variables were not selected because they were determined
to be the fourteen most important measures of a soccer team. Rather, they are the variables that remained
after removing highly redundant variables that contributed to the poor conditioning of the covariance ma-
trix and therefore threatened the stability of the whitening transformation. The final selection therefore
represents a compromise between maintaining as much information from the original dataset as possible and
obtaining a covariance matrix suitable for whitening. Due to these limitations, the Similarity Score should
be interpreted as a measure of similarity between the available statistical profiles of two team-seasons rather
than as a complete measure of either team quality or playing style.
    Returning to the discussion on whitening, we see that with our pruning complete, the covariance matrix
has arrived at a condition number of ≈ 7,500, with eigenvalues ranging from 4513 to 0.6.




                      Figure 4: Updated eigenvalues of the 14 × 14 covariance matrix

    With 0.6 being our smallest eigenvalue and our condition number having dropped from ≈ 1017 to 7,500,
the matrix is sufficiently well conditioned to support a stable whitening. Now that our pruning is complete,
the actual whitening process can take place. The goal of whitening is to ensure that the data has the following
statistical properties: We want the mean of the data to be 0, each transformed variable to have variance
1, and the covariance between different transformed variables to be 0. Since each transformed variable has
variance 1 and 0 covariance with the other transformed variables, this also means that the transformed


                                                      8
variables have 0 correlation with one another. To obtain a mean of 0, we can first center the data. This
is a simple process in which the mean of each variable is found, and then subtracted from each data point.
What this means practically is that if the data point was below the mean, it is now negative and if it was
above the mean, it stays positive. The new mean of all this data will then be 0, and the centering will be
complete. We perform this process because we wish for the whitening transformation to work regardless of
the different means that each variable had before whitening, so centering the data leaves all variables with
mean 0 and places them around a common center.
    With centering complete, recall earlier in the section how one of the requirements for whitening was
an invertible covariance matrix. We are now ready to demonstrate the need for this requirement as we
complete the whitening process. For the sake of notational convention, we will denote the covariance matrix
as Σ. In this project, we use the Mahalanobis/ZCA whitening transformation, a symmetric covariance-based
                                                         1                                          1
whitening transformation whose whitening matrix is Σ− 2 [6]. The whitening matrix we need is Σ− 2 , which
we will obtain through a technique from linear algebra called eigendecomposition. First, we can express Σ as

                                                 Σ = U ΛU T
where U is the matrix containing all of Σ’s eigenvectors, U T is the transpose of U (all of U ’s rows become
its columns and its columns become its rows), and Λ is a diagonal matrix containing Σ’s eigenvalues. A
diagonal matrix in this case is a matrix where all entries off the main diagonal of the matrix are 0. The
columns of U contain the principal directions of variation in the data, while Λ contains the magnitude of the
variance along each of these directions. When combined, these matrices reconstruct Σ, which contains the
variance and covariance structure of our data [13].
    It is important to remember that each diagonal entry λi of Λ represents the variance    √ along its corre-
sponding eigenvector direction. Since standard deviation is the square root of variance, λi represents the
standard deviation along that direction. To make the variance in each direction equal to 1, we therefore
scale the data in that direction by
                                                      1
                                                     √ .
                                                       λi
    Because variance is affected by the square of this scaling factor, the resulting variance becomes
                                                     2
                                                   1
                                            λi √         = 1.
                                                   λi
   This step also demonstrates why we require the covariance matrix to be invertible. If any eigenvalue were
equal to 0, then
                                                      1
                                                     √
                                                       λi
    would be undefined, and the standard whitening transformation could not be performed. Even if λi
is nonzero but still very close to 0, as we observed earlier, the scaling factor √1λ can become extremely
                                                                                    i
large. This can excessively magnify small amounts of noise or numerical error in that direction, making the
whitening transformation unstable. On the other hand, λi being large would result in its scaling factor √1λ
                                                                                                           i
being very small, meaning both variation and noise in the data are being scaled down rather than up by this
process.
    We can now construct a new diagonal matrix by replacing each eigenvalue λi in Λ with its inverse square
       −1
root λi 2 = √1λ . This gives
               i                               1                     
                                                √
                                                  λ1
                                                       0   ···    0
                                               0     √1   ···    0 
                                        − 21
                                                       λ2            
                                      Λ      = .
                                                      ..   ..     .. 
                                               ..      .      .
                                                                      
                                                                    . 
                                                                   1
                                                 0     0   · · · √λ
                                                                    14

since raising each entry to a certain power in a diagonal matrix is the same as taking said diagonal matrix
                                       1
to that power. We can now insert Λ− 2 into our equation above to obtain
                                                 1         1
                                              Σ− 2 = U Λ− 2 U T


                                                      9
which is the desired whitening matrix [6]. Note that U and U T are unchanged, meaning the 14 principal
                                             1
directions are unchanged. Substituting Λ− 2 for Λ in the equation only changes how much the data is scaled
in those directions. Although we cannot directly visualize our data in 14-dimensional space, its covariance
structure after whitening would resemble the simplified whitening illustration shown in Figure 2. If we
could visualize the transformed data, we would see the same key properties demonstrated in that figure: the
data remain centered at 0, the variance along each principal direction has been standardized to 1, and the
covariance between different transformed variables is 0.
    To finish the process of whitening, we now just need to take our centered data matrix with mean 0 and
                                                1
multiply that with the whitening matrix, Σ− 2 , that we just obtained. This will result in a matrix with the
dimensions of our original data matrix, 500×14, but containing the transformed, whitened data. To ensure
the whitening worked correctly, we can check the covariance matrix of this new matrix of whitened data. If
the transformation was successful, then each variable should have variance 1, and the covariance between
different transformed variables will be 0. These properties imply that the covariance matrix of our whitened
data is in fact the identity matrix. In this case, the identity matrix would have 1 in each entry on the main
diagonal, representing that variable’s variance, and 0 in each off-diagonal entry, representing the covariance.
Running this check in R, this is the output yielded:




                     Figure 5: R output of the covariance matrix of the whitened data

   Since the covariance matrix of our new data is approximately the identity matrix to R’s displayed nu-
merical precision, this provides direct confirmation that the whitening transformation produced the intended
covariance structure.


7    Shiny App Analysis and Discussion
With our whitening complete, we can finally begin our analysis of the data and the construction of the
Similarity Score. Part of the project’s goal was to build an app that would help users explore the data
through Shiny. However, we can still perform some analysis using base R and some packages.
    In its most basic form, the Soccer Similarity Score is simply the distance that is returned after taking
either Euclidean distance or Mahalanobis distance between two teams’ statistical profiles. One can interpret
a lower raw distance, or in this case a lower Similarity Score, as showing that teams are more similar. This
number is calculated from a 14-dimensional representation of each team-season, and so the specific value has
no practical interpretation in and of itself, especially post-whitening. However, when we observe the Score in
relation to all other Scores, we can get an idea about whether two teams have relatively similar or dissimilar
statistical profiles. To begin our analysis, Figure 6 and Table 4 summarize the distribution and descriptive
statistics of the dataset below:



                                                      10
                   Figure 6: Boxplot of the distribution of distances, or Similarity Scores



                         Table 4: Summary statistics before and after whitening
             Space                      Mean      SD Min        Q1 Median       Q3            Max
             Euclidean (Pre-Whitening)   5.13 1.28 1.03 4.22             5.05 5.95            11.5
             Whitened                    5.10 1.02 1.20 4.41             5.07 5.76            10.7

    Note in the table that the standard deviation of the distribution of the Scores dropped noticeably in the
whitened space. While this is an interesting descriptive change in the distribution of the Scores, a decrease
in the standard deviation of pairwise distances is not itself a requirement of whitening. The identity matrix
covariance test shown in Figure 5 provides the direct confirmation that the whitening transformation worked
as intended.
    There is another interpretation of the Similarity Score available in the Shiny app where the Score repre-
sents a team’s percentile in similarity rather than its raw distance. This percentile represents the percentage
of all team-season pairings that the selected pair is more similar than, so a higher percentile indicates
greater relative similarity. In terms of contextualizing just how similar a team is to another, this version of
the Similarity Score is much easier to interpret.
    The overarching theme of the rest of this analysis will be to compare our dataset before and after it was
whitened to see if there are any meaningful differences. What we expect to see is that due to the double-
counting problem in the ordinary Euclidean distance formula mentioned earlier, overlapping information
contained in correlated variables may receive more weight than intended. After whitening accounts for these
relationships, we may therefore observe changes in the relative distances between team-seasons. For this
reason, all questions answered in this analysis will contain a comparison of results from both the Euclidean
and Mahalanobis outputs.
    The first set of questions we will answer will be those contained within the functions of the Shiny app.


                                                      11
The app contains an option to switch between Euclidean and whitened datasets, as well as between the
raw-distance and percentile versions of the Similarity Score:




                        Figure 7: Overview of all available modes of the Shiny app

   The app also contains 4 tabs:




                         Figure 8: Overview of all available tabs in the Shiny app

   Each tab will allow for different analysis of the dataset to be performed. The first tab, Find Similar
Teams, allows us to input a year from 2000–2025 (the years contained in the dataset) and select a team in
the Premier League that year. The app will then calculate the distance from that team to every other team,
and return the teams with the lowest distance. For the sake of retaining all possible information for our
comparisons, visuals will be in “Raw Distance” mode rather than percentile mode unless stated otherwise.
   Consider a team such as 2018/19 Fulham:




  Figure 9: Top 10 most similar teams to 2018/19 Fulham in Euclidean and whitened space, respectively

    The image on the left shows the Euclidean Similarity Score/distance, while the image to the right shows
the whitened Similarity Score. Given how difficult the Scores would be to interpret on their own, the app
also attaches labels that range from “Very Similar” to “Quite Different” for ease of interpretation. We can
observe that most teams stay in Fulham’s top 10 most similar teams in both spaces, but there are some teams
that are excluded/included depending on the distance type selected. It does seem, however, that 2019/20
Norwich City is comfortably the closest team to 2018/19 Fulham. The changes in the remaining rankings
demonstrate that accounting for the relationships between the variables did change the relative similarity
between the team-seasons.


                                                    12
    The second tab of the Shiny app is Compare Two Teams. This tab allows you to select any two teams
in the dataset and find their Similarity Score. The app will always show the average Score depending on the
mode you’re in for a comparison, as well as the label.




    Figure 10: Comparison of 2019/20 Arsenal and 2020/21 Burnley in Euclidean and whitened space

    This comparison shows the Similarity Score of 2019/20 Arsenal and 2020/21 Burnley. We can note that
the change in relative similarity between these two teams across the two spaces resulted in the app assigning
a different similarity label to them.
    The third tab of the Shiny app is called Dataset Overview, and it shows several summaries. The first is
a set of fast facts about the dataset in each space, as well as a quick visual of the distribution.




                   Figure 11: Euclidean vs. whitened data distributions and summaries

    These images give us a couple of insights into the data that the first two tabs and our boxplot have
been hinting at. The numerical summaries of the Euclidean and whitened distance distributions differ,
as do the shapes of the two distributions. The visual distributions also differ in shape: the Euclidean
distribution appears more right-skewed, meaning that it has a longer tail toward larger distances, while the
whitened distribution appears more symmetric and less right-skewed. These changes show that accounting
for covariance altered the overall distribution of pairwise distances. Because the Euclidean and whitened
Scores are measured in different geometric spaces, however, their raw values are not meant to be compared
directly.
    The Dataset Overview also reports the globally most and least similar team-season pairings, as well as
the teams with the lowest and highest average distances to all other teams. These summaries are shown
below for both spaces.




                  Figure 12: Most similar team pairings in Euclidean vs. whitened space



                                                     13
                  Figure 13: Least similar team pairings in Euclidean vs. whitened space




       Figure 14: Most statistically typical teams by average Score in Euclidean vs. whitened space




       Figure 15: Most statistically unique teams by average Score in Euclidean vs. whitened space

   The fourth and final tab is a tab called Season Journey. A question to ask of the dataset is whether or
not teams remain similar from season to season. This tab answers this question by allowing one to view a
team’s Similarity Score with itself from year to year. Note as well that Scores are in percentile mode for this
tab, as it is easier to interpret results if we use percentiles rather than the actual raw distance.




                                                      14
             Figure 16: Fulham’s Season Journey in Euclidean and whitened percentile modes

    As we can see in Figure 16, the average Similarity Score between a particular team’s previous and
subsequent year falls around the 90th percentile. One possible explanation for this result is that teams often
retain many of their players and staff from season to season, which could contribute to similarity across
team-seasons. As can be seen in this example, however, there were some dissimilar transitions, so it should
not be assumed generally that teams will transition very stably from year to year.
    This tab also takes into account if a team was relegated, a previously undiscussed feature of the English
Premier League. When a team finishes in the bottom three spots of the Premier League, they are sent down
to the second tier of English soccer, known as the Championship, in a process known as relegation. If a
team finishes high enough in the Championship, they earn promotion to the Premier League for the next
season. This creates a revolving-door effect in which the bottom three teams are relegated from the Premier
League at the end of each season, and three promoted teams take their place at the start of the next season.
However, this creates a problem for the League Journey tab as it is possible for teams to leave and/or rejoin
the Premier League, and therefore our dataset from season to season.
    The Shiny app handles this by comparing a team’s last season in the Premier League with the next season
they were in the Premier League, denoting this gap with a yellow dashed line. If a team leaves the Premier
League and does not return within the dataset, its journey ends after its last Premier League season, and
teams with fewer than two seasons in the Premier League return an error as there is not enough information
to create a Season Journey. These results can be seen in Figures 17 and 18, respectively.




                                                     15
  Figure 17: Swansea City’s Season Journey ending after its final Premier League season in the dataset




        Figure 18: Error returned for a team with only one Premier League season in the dataset

    Though not always the case, one possible explanation for lower Similarity Scores across relegation gaps
is that teams may undergo substantial changes in personnel or other team characteristics before returning to
the Premier League. These changes could contribute to the lower similarity observed across some relegation
gaps.
    There are a few more questions that can be answered by using more traditional R packages outside
of our app as well. One theory among fans of the sport is that the game has changed over the years,
and that teams today may have different statistical profiles from those of the past. We can run a linear
regression on the data where our explanatory variable is the gap in years between two teams and the
response is the distance/Similarity Score. However, because each team-season appears in many different
pairwise comparisons, these distance observations are not fully independent. The regression should therefore
be interpreted as a descriptive analysis of the relationship between year gap and distance rather than as a
formal hypothesis test. When we perform this regression and graph it for both the whitened and Euclidean
outputs, we obtain these results:




             Figure 19: Linear regression output for Similarity Score with respect to year gap




                                                    16
               Figure 20: Similarity Score versus year gap in Euclidean and whitened space

    Both regressions show a positive relationship between year gap and Similarity Score, suggesting that team-
seasons farther apart in time tend to have somewhat larger statistical distances. Given the independence
limitation discussed above, the ordinary regression p-values should not be interpreted as formal evidence of
statistical significance. The R2 values, or the proportion of observed variation accounted for by our model,
provide more useful descriptive insight. Examining them, they show us that in Euclidean space, year gap
explains ∼18% of the variation in the data, and in the whitened space it explains ∼6% of the variation in
Similarity Scores/Distance. This suggests that temporal distance is related to statistical similarity, but that
year gap alone accounts for only a limited portion of the variation, particularly after whitening.
    Finally, we can examine whether or not the average Similarity Score of teams in the same season was
high or low. These figures below illustrate the homogeneity of teams within a season, or whether they all
had relatively similar or dissimilar statistical profiles during that season.




          Figure 21: Within-season team similarity in Euclidean and whitened space, respectively

    We notice that in the Euclidean space, several seasons deviate noticeably from the overall trend, including
2002/03, 2004/05, 2015/16, and 2020/21. Higher values, such as those observed for 2004/05 and 2019/20,
indicate that teams’ statistical profiles were more dispersed within those seasons, while lower values, such
as those observed for 2002/03 and 2014/15, indicate that teams’ statistical profiles were more similar to one
another on average. In the whitened space, several of the same seasons, including 2002/03, 2004/05, and
2020/21, remain relatively unusual, while some of the other deviations seen in Euclidean space lie closer to
the overall trend after accounting for covariance among the variables.




                                                      17
8    Conclusion and Future Work
After analysis, it can be determined that the whitening transformation had its intended mathematical effect
on the data. Figure 5 shows that the covariance matrix of the whitened data is approximately the identity
matrix to R’s displayed numerical precision, demonstrating that the transformation produced the intended
covariance structure. The substantial improvement in the condition number before whitening also supports
that the transformation was performed on a sufficiently stable covariance matrix. Determining the practical
effect of whitening on the interpretation of the data is more difficult. Results from Figures 11, 20, and 21 show
that accounting for covariance changed several of the relationships and distributions observed in the dataset.
For example, the whitened distance distribution appears more symmetric and less right-skewed than the
Euclidean distribution. These changes are descriptive consequences of applying Mahalanobis distance rather
than additional evidence that the whitening transformation itself was successful. Many of the same broad
relationships remained present under both Euclidean and Mahalanobis distance, although the Mahalanobis
version of the Similarity Score changed the relative strength and ranking of some similarity relationships
after accounting for covariance between the variables.
    There are also important limitations to what the current Similarity Score represents. As discussed after
obtaining the final 14 variables, these variables were retained primarily because they allowed for a stable
whitening transformation rather than because they were determined to be the most complete measures of
team quality or playing style. For example, the Similarity Score determined that 2003/04 Arsenal, who lost
no games across the entire Premier League season, was most similar to 2010/11 Everton, who finished with
10 losses. This does not necessarily indicate a failure of the Similarity Score, but instead demonstrates that
teams with substantially different competitive outcomes can still have similar profiles across the variables
retained in this analysis. The current Similarity Score should therefore be interpreted as a proof of concept
for comparing statistical profiles rather than as a complete measure of team quality, playing style, or future
performance.
    There are numerous ways that future work could improve or expand the Similarity Score. A dataset
containing variables more directly related to playing style, such as possession, pressing, passing patterns, or
spatial information such as player and team heat maps, could make the same general methodology better
suited to measuring stylistic similarity. Recent research supports this direction. Chacoma and Billoni
used event-based team metrics with Principal Component Analysis (PCA) to identify interpretable playing
styles in major European leagues, while Gu et al.’s systematic review highlights dimensionality reduction,
unsupervised learning, and spatiotemporal tracking data as useful approaches for identifying playing styles
[14, 15]. Any new set of variables would still require examination of its covariance structure, conditioning,
and potential redundancies before whitening.
    Another possible extension would be to compare relegated teams with non-relegated teams across equiv-
alent gaps in time. This could help determine whether the lower similarity observed across some relegation
gaps is associated with relegation itself or simply with the additional time between Premier League appear-
ances. Finally, the Similarity Score could also theoretically be expanded to include other leagues. However,
adding new leagues would require reexamining variable availability, the covariance structure, the condition
number, and the whitening transformation for the expanded dataset rather than simply appending additional
observations. If differences in league strength are important to the intended interpretation of the Score, an
additional adjustment for league strength may also be warranted.


9    Code, Data, and Application Availability
The underlying soccer statistics used to construct the dataset were obtained from FBref, as described in
Sections 2 and 3. To avoid redistributing FBref-derived data or publicly deploying an interactive tool based
on those data, the underlying dataset, project repository, and Shiny application used in this study are not
publicly distributed.
    The statistical methodology used to construct the Soccer Similarity Score, including the variable-selection
process, covariance analysis, whitening transformation, and distance calculations, is described throughout
this paper so that the mathematical construction of the Score remains transparent.




                                                       18
10     Acknowledgments
The author would like to thank Dr. Michael Weselcouch for his support throughout the project as well as
his help in refining the interpretation of the Similarity Score based on the results found.


References
 [1] The Football Association (2024), Celebrating Ebenezer Cobb Morley, The Football Association,
     https://www.thefa.com/news/2024/nov/20/celebrating-ebeneezer-cobb-morley.
 [2] Sibilski, Leszek (2015), Can FIFA become a role model for sustainable development?, Brookings
     Institution, https://www.brookings.edu/articles/can-fifa-become-a-role-model-for-susta
     inable-development/.

 [3] FIFA (2021), The Football Landscape, The Vision 2020–2023, FIFA Publications,
     https://publications.fifa.com/en/vision-report-2021/the-football-landscape/.
 [4] Sports Reference LLC (n.d.), FBref.com, Sports Reference, https://fbref.com/.
 [5] Twomey, Liam (2026), FBref and Opta: The data break-up that sent soccer’s analytics world into
     meltdown, The Athletic, https://www.nytimes.com/athletic/7002196/2026/01/28/fbref-opta-f
     ootball-data-soccer-analytics/.
 [6] Strimmer, Korbinian (2025), Multivariate Statistics and Machine Learning, MATH38161 Lecture
     Notes, Department of Mathematics, University of Manchester, https:
     //strimmerlab.github.io/publications/lecture-notes/MATH38161/03-transformations.html.

 [7] Kessy, Agnan; Lewin, Alex; Strimmer, Korbinian (2018), Optimal Whitening and Decorrelation, The
     American Statistician, 72(4), 309–314, https://doi.org/10.1080/00031305.2016.1277159.
 [8] Beezer, Robert A. (2021), A First Course in Linear Algebra, Open Textbooks, 2, Marshall Digital
     Scholar, https://mds.marshall.edu/oa-textbooks/2.

 [9] Pennsylvania State University Department of Statistics (n.d.), Principal Components Analysis (PCA),
     STAT 505: Applied Multivariate Statistical Analysis,
     https://online.stat.psu.edu/stat505/Lesson11.
[10] Moler, Cleve (2017), What Is the Condition Number of a Matrix?, Cleve’s Corner, MathWorks, https:
     //blogs.mathworks.com/cleve/2017/07/17/what-is-the-condition-number-of-a-matrix/.

[11] National Institute of Standards and Technology (2011), Matrix Condition Number, Dataplot Reference
     Manual,
     https://www.itl.nist.gov/div898/software/dataplot/refman2/auxillar/matrcond.htm.
[12] R Core Team (n.d.), Numerical Characteristics of the Machine, R Base Documentation,
     https://search.r-project.org/R/refmans/base/html/zMachine.html.

[13] University of Illinois Urbana-Champaign CS 357 Course Staff (n.d.), Principal Component Analysis
     (PCA), CS 357 Textbook, https://cs357.cs.illinois.edu/textbook/notes/pca.html.
[14] Chacoma, Andres; Billoni, Orlando V. (2025), Data-driven approach to defining football styles in major
     leagues, Chaos, Solitons & Fractals, 200, 116926, https://doi.org/10.1016/j.chaos.2025.116926.

[15] Gu, Linda, et al. (2025), Playing style identification in team sports: A systematic review from
     statistical dimensionality reduction to unsupervised machine learning, International Journal of Sports
     Science & Coaching, 20(6), 2742–2761, https://doi.org/10.1177/17479541251372586.




                                                     19
