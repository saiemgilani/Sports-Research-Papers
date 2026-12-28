<!-- source: library/preprints/arXiv/2026/2026 - The triumphs and tragedies of fandom Emotional arcs in NFL tweets - Kollrack et al.pdf -->
<!-- item: https://arxiv.org/abs/2607.18461 -->
<!-- authors: Elisabeth Kollrack, Michael V. Arnold, Peter Sheridan Dodds, Christopher M. Danforth -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-28; equations, tables and figures are NOT preserved - consult the PDF for those -->

# The triumphs and tragedies of fandom: Emotional arcs in NFL tweets

                                                    The triumphs and tragedies of fandom: Emotional arcs in NFL tweets

                                         Elisabeth Kollrack,1, 2, ∗ Michael V. Arnold,2, 3 Peter Sheridan Dodds,2, 3, 4, 5, 6, 7 and Christopher M. Danforth1, 2, 3, 4, †
                                                           1
                                                               Department of Mathematics & Statistics, University of Vermont, Burlington, VT 05405
                                                                       2
                                                                         Computational Story Lab, University of Vermont, Burlington, VT 05405
                                                                 3
                                                                   Vermont Complex Systems Institute, University of Vermont, Burlington, VT 05405
                                                               4
                                                                 Vermont Advanced Computing Center, University of Vermont, Burlington, VT 05405
                                                                   5
                                                                     Department of Computer Science, University of Vermont, Burlington, VT 05405
                                                                          6
                                                                            Santa Fe Institute, 1399 Hyde Park Rd, Santa Fe, NM 87501, US
                                                                          7
                                                                            Complexity Science Hub, Metternichgasse 8, 1030 Vienna, Austria
                                                                                                  (Dated: July 22, 2026)
                                                      Online fandom communities influence public opinion toward movies, musicians, and sports teams.
                                                      Using a corpus of game-referencing tweets, we measure variation in sentiment toward National
                                                      Football League (NFL) teams driven by geography, game outcomes, and team performance for the
                                                      2011–2014 NFL seasons. We estimate a fandom radius for each team, identifying regions where
                                                      engagement exceeds background levels of discussion. We find sentiment for both winning and losing
                                                      teams is positive immediately prior to games, drops at kickoff, and rebounds slightly during halftime.
                                                      After halftime however, the trajectories diverge: Sentiment for winning teams increases toward the
                                                      end of the game, while sentiment for losing teams remains low, though both end up below their start
                                                      of game levels. Finally, a comparison between sentiment and win percentage reveals a weak positive
                                                      relationship, suggesting that while team success contributes to fandom happiness, other factors also
                                                      influence how fans discuss the NFL on social media. Our work contributes to a growing body of
arXiv:2607.18461v1 [cs.CY] 20 Jul 2026




                                                      computational social science research that quantifies the many aspects of modern fandom.


                                                          I.     INTRODUCTION                              tweets based on keywords and context as an early indica-
                                                                                                           tor of events. Filters were also used to track the location
                                                                                                           and severity of events. Event tracking could be helpful in
                                         Mobile devices have allowed fans to engage with profes-           the present research to determine which team the author
                                         sional sports without being physically present at games           of a tweet likely supports. When implemented in Japan,
                                         [1]. Through digital platforms and social media, fans             earthquakes of seismic intensity 3 or higher were detect-
                                         can interact and react with one another in real time,             ed by the algorithm. In some cases, this system detected
                                         sharing moments of joy, frustration, and record-breaking          earthquakes faster than the Japan Meteorological Agen-
                                         achievements [2]. For example, Twitter provides time-             cy, taking advantage of social media users as a proxy for
                                         stamped and geo-tagged text, making it a valuable source          seismometer sensors.
                                         for studying fan engagement [3]. More recently, the pro-
                                         liferation of sports gambling and prediction markets has          Twitter is a key platform for social media engagement in
                                         further driven online engagement. Twitter allows sports           the context of sports. Einsle et al. examined how user
                                         bettors to exchange information, react to live events, and        interactions such as likes, comments, and shares boost fan
                                         influence one another’s wagering behavior [4].                    engagement [7]. By enabling retweets and replies, Twit-
                                                                                                           ter allows fans to interact with one another in real time
                                         Prior work has used Twitter data to describe and explain
                                                                                                           and quickly share updates about games. Social media
                                         the dynamics of collective attention across vastly differ-
                                                                                                           allows fans to remain connected and avoid missing major
                                         ent types of events. Arnold et al. [5] examined tweets
                                                                                                           events if they are not watching a game live. Fear of Miss-
                                         involving the names of hurricanes and compared public
                                                                                                           ing Out (FoMO) leads to Continuous Partial Attention
                                         attention on social media to hurricane severity. The key
                                                                                                           (CPA), where fans interact on social media while watch-
                                         findings were that stronger hurricanes generated more
                                                                                                           ing games [8]. Twitter is especially useful for aggregat-
                                         engagement regardless of death toll, and that storms
                                                                                                           ing discussions about sporting events because hashtags
                                         affecting the continental United States received substan-
                                                                                                           help organize conversations and increase the visibility of
                                         tially more attention than those impacting regions such
                                                                                                           trending topics.
                                         as Puerto Rico. Their results suggest that Twitter
                                         engagement can influence disaster response and the allo-          Smith researched differences between fans who tweet dur-
                                         cation of funding and aid.                                        ing games and those who tweet after games [9]. The
                                         Twitter is also used for real-time event detection. Saka-         study explores how Twitter use affects fans’ enjoyment
                                         ki et al. [6] created a Support Vector Machine to track           of events and the role of Twitter as a second screen. The
                                                                                                           authors found that fans who used Twitter while watching
                                                                                                           games appeared to enjoy the experience more than those
                                                                                                           who only read tweets. They also found that fans who
                                         ∗ elisabeth.kollrack@uvm.edu
                                                                                                           interacted with others online were more interested in the
                                         † chris.danforth@uvm.edu
                                                                                                           game and reported higher enjoyment. These results sug-

                                         Typeset by REVTEX
2

gest that Twitter interaction provides fans with a sense     To construct these arcs, the authors divided each story
of community, which enhances enjoyment.                      into 10,000 word segments and assigned a happiness score
                                                             to each segment based on the words it contained. These
Geographic identity also plays a role in how fans main-      scores formed a time series representing the emotional
tain loyalty to teams outside their local market. Reifurth   trajectory of the story. They applied three independent
et al. surveyed 920 nonlocal U.S. sports fans and found      methods for this analysis: Singular Value Decomposi-
that physical distance from a team did not weaken team       tion (SVD), hierarchical clustering, and a neural net-
identification [10]. Fans who identified with the city of    work. Notably, all three approaches converged on the
their favorite team showed stronger loyalty than those       same set of results, strengthening their findings. The
who identified with a broader region. These results sug-     analysis revealed six fundamental emotional arc patterns
gest that fandom is shaped not just by proximity, but        that characterize the majority of stories. One of these,
by psychological connections to place. For this research,    the “Man in a Hole” arc, consists of a decline in senti-
geotagged tweet distributions may reflect these geograph-    ment followed by a recovery, and is particularly relevant
ic identity patterns, helping explain why certain teams      to our research, as discussed later in this paper.
attract fan activity far from their home markets.
                                                             Storywrangler is a natural language processing tool
A study by Chierichetti et al. [11] used real-time event     developed to track sociolinguistic and cultural trends
data to examine how large populations responded to           [16]. The system analyzes over 100 billion tweets and
major events such as the Super Bowl [12], award shows,       allows one to explore word popularity, cultural shifts, and
and the World Cup. These events were detected using          social amplification. Tweets are broken up into n-grams
tweet volume and recent activity. The authors found          (sequences of words) and analyzed by frequency, rank,
that during games, original tweets increase while replies    and popularity as measured by retweets. Our research
and retweets decrease. After games, the opposite pattern     uses a similar approach, as it searches for Twitter hash-
emerges, with replies and retweets becoming more com-        tags (team names) and tracks their frequencies through
mon. The researchers used a logistic regression classifier   time. Storywrangler has been used previously to analyze
to detect events and a probabilistic model to differenti-    social movements (#BlackLivesMatter, #MeToo), pol-
ate between general tweeting and event based tweeting.       itics, COVID-19, and popular culture, providing useful
For our research, it is important to ensure that tweets      insights into human communication dynamics[17–21].
referring to the game are tracked rather than all tweets
posted during the game.                                      Fandom often extends beyond a team’s physical location.
                                                             The present study uses social media to estimate the geo-
Corney [13] conducted similar research and used word fre-    graphic extent of sports fandom empirically, which we
quency to identify popular topics. The study focused on      refer to as the “fandom radii”. Rather than relying on
FA Cup finals and examined significant moments during        traditional measures such as ticket sales or surveys, we
matches. Their system used clustering to detect impor-       use geotagged tweets to identify where fans are locat-
tant moments, including those occurring during over-         ed. This study analyzes how sentiment differs across
lapping events. The authors were able to distinguish         fandoms as well as between winning and losing teams
between different teams’ fans and how they reacted dif-      during games.
ferently to the same event. Their methods successfully
detected most major events, such as goals and saves, dur-    Together, these studies demonstrate that Twitter data
ing World Cup finals.                                        can be used to detect events, measure attention, and infer
                                                             collective behavior in real time. Building on this litera-
Twitter data has also been used to measure societal hap-     ture, the following section outlines the data and methods
piness over time. Dodds et al. [14] created the Hedo-        used to identify and analyze geographic patterns of sports
nometer, a tool that assigns happiness scores based on       fandom using geotagged tweets.
the words used in tweets. The Hedonometer found that
Saturday is the “happiest” day of the week and Tuesday
the “saddest.” Holidays tend to be associated with high-                         II.   METHODS
er happiness scores, while natural disasters and celebrity
deaths correspond to decreases. Words such as “love”
and “food” are associated with higher happiness, while       Twitter data used for this project were collected through
words such as “hate” and “funeral” are associated with       the Vermont Advanced Computing Center (VACC).
lower happiness. The Hedonometer can be used as a            Twitter’s Decahose API provides access to a random 10%
real-time tracker of population level mood, as well as for   sample of all public tweets from September 2008 through
event detection and analysis of public responses. This       June 2023. Each tweet includes metadata such as the
instrument is especially helpful for examining how fan-      tweet text, timestamp, and geographic coordinates when
dom reactions differ based on team success.                  available.
Reagan et al. used Hedonometer to analyze emotional          The dataset for this study consists of tweets authored
arcs in a corpus of fiction from Project Gutenberg [15].     during the 2011 through 2014 National Football League
                                                                                                                        3

TABLE I: Example calculations of fandom radius components for selected NFL teams. For each team, the table
reports normalized tweet activity at the city center A(M1 ), the index k at which the 70% cumulative population
threshold is reached, the corresponding baseline distance dbaseline , the number of metropolitan areas N used to
compute baseline activity, the baseline activity level Abaseline , and the resulting fandom radius Rfandom .

Team                           A(M1 )          k          dbaseline (km)        N            Abaseline      Rfandom (km)
Seattle Seahawks                 56           250              3738             55            0.92               782
Dallas Cowboys                   29           266              1975             86            3.03               369
New England Patriots             29           241              2578             83             1.6               232
Baltimore Ravens                 45           213              2011             73            0.94               121



(NFL) regular seasons. The 2011 season began on               tially joined with the metropolitan regions used in the
September 8, 2011, and the 2014 regular season con-           geographic analysis.
cluded on December 28, 2014. Only tweets authored
                                                              To quantify the geographic extent of each NFL team’s
during the regular season are included in the dataset.
                                                              fanbase, we define and compute a fandom radius based
We chose this time period based on the fact that geo-
                                                              on the spatial distribution of geolocated Twitter activ-
tagged messages, a functionality that became available
                                                              ity. Each geo-tagged tweet is associated with latitude
in 2010, became less common following design changes in
                                                              and longitude coordinates, and distances are measured
the Twitter mobile app in 2015.
                                                              relative to a team specific city center. For consistency
Tweets were collected surrounding each NFL game               across teams, the city center is defined using the primary
played during the study period (2011-2014). For every         city, often referenced in the team’s name, rather than the
game involving a given team, a seven day window is con-       physical location of the stadium. For example, the New
structed spanning three days before the game through          England Patriots play their home games in Foxborough,
three days after the game. Tweets were retrieved if they      Massachusetts, but the geographic center of Boston is
occurred within this window and contained team related        used as the team’s reference point. This choice reflects
hashtags. Tweet timestamps were recorded in Coordi-           the broader metropolitan identity of each franchise rather
nated Universal Time (UTC), while official game kickoff       than stadium specific geography.
times were listed in Eastern Time (ET). To ensure con-
                                                              Tweets are spatially joined to U.S. Core Based Statis-
sistency, all game times were converted to UTC using
                                                              tical Areas (CBSAs), representing major metropolitan
Python’s pytz package prior to constructing the time
                                                              regions, using geopandas. Distances between tweet loca-
windows.
                                                              tions and team city centers are computed using a pro-
Hashtags were defined for each team using a prede-            jected coordinate system (EPSG:5070) to ensure accurate
fined set of team identifiers, including team mascots         measurements in kilometers. For each metropolitan area,
(e.g., #Bills) and full team names (e.g., #BuffaloBills;      we calculate the mean distance of its associated tweets
see Appendix Table A1). In addition, matchup specific         from the city center as well as the total number of tweets
hashtags were generated for each game using both team         originating within that region. Metropolitan areas vary
abbreviations (e.g., #NEvsBUF and #BUFvsNE). Hash-            substantially in population size, and so raw tweet counts
tag matching is performed in a case insensitive manner.       are normalized by population to allow accurate compari-
                                                              son across regions. Tweet activity is expressed as tweets
Tweets were retrieved separately for each hashtag and         per 100,000 residents using season specific metropolitan
then combined into a single dataset. Duplicate tweets         population estimates. Normalized tweet activity for each
resulting from multiple hashtag matches were removed          metropolitan area, A(Mi ), is defined as follows:
using unique tweet identifiers. For each tweet, meta-
data were recorded including the associated team, their
opponent, game identifier, season, home/away designa-                                  Tweets(Mi )
tion, and game timestamp.                                                  A(Mi ) =                   × 100,000       (1)
                                                                                      Population(Mi )
Metropolitan population data were obtained at the Core
Based Statistical Area (CBSA) level using annual popu-        Metropolitan areas are then ordered by increasing dis-
lation estimates from 2011 through 2014. The dataset is       tance from the team’s city center, and their popula-
restricted to Metropolitan Statistical Areas. Season spe-     tions are cumulatively summed. The metropolitan areas
cific population estimates were used for analyses conduct-    are represented by M1 , M2 , . . . , Mn and are sorted by
ed at the yearly level. For analyses aggregating across all   increasing distance di from the team’s city center. We
seasons, the average population across the four years is      define a core region as the set of metropolitan areas
calculated and used as the population measure. Popula-        whose combined population accounts for at least 70% of
tion estimates were merged with a CBSA shapefile using        the total population represented in the data. The base-
CBSA identifiers, allowing population data to be spa-         line distance, dbaseline , is defined as the distance of the
4

metropolitan area at which this 70% population thresh-                   Tweets were grouped by fandom and assigned an over-
old is first reached. Formally, this distance is given by:               all happiness score based on the words they contained.
                                                                         To prevent certain terms from biasing sentiment, words
                                                                         such as team names and player names (e.g., “Cowboys,”
       dbaseline = dk ,                                                  “Redskins,” “Eagles,” “Cousins”) were removed using
                          (                                    )         pattern matching with regular expressions (See Table A2
                                 m                  n
                                 X                  X              (2)   in Appendix). After this cleaning step, tweets containing
              k = min m :              Pi ≥ 0.70          Pi
                                                                         game-specific hashtags (e.g., #NEvsBUF) were included
                                 i=1                i=1
                                                                         in the datasets for both teams involved in the game. This
                                                                         means certain tweets were included twice, once for each
Here, k represents the index of the metropolitan area                    team, but this double counting occurs uniformly across
at which the cumulative population first reaches at least                all games and teams, ensuring that the relative compar-
70% of the total population. In other words, Mk is the                   isons of team and fandom sentiment remain valid. Most
outermost metropolitan area included in the core region                  NFL related tweets in the dataset fell within a range of
when aggregating outward from the team’s city center.                    approximately 5.8 to 6.2, indicating slightly positive sen-
dbaseline is intended to capture a team’s primary regional               timent on average, comparable to the range observed for
market.                                                                  all English tweets on http://www.hedonometer.org.
Baseline tweet activity, Abaseline , is calculated as the                Sentiment is analyzed using two approaches. The first
average normalized tweet activity across all metropoli-                  approach considered all tweets mentioning a given team,
tan areas located at distances greater than or equal to                  regardless of geographic location. For each team, tweet
the baseline distance. Baseline activity is defined as:                  text containing aforementioned hashtags is aggregated
                                                                         and an average happiness score is calculated. The second
                           1        X
                                                                         approach analyzed sentiment at the fandom level. In this
             Abaseline =                         A(Mi )            (3)
                           N                                             case, only tweets originating from within the geograph-
                               i:di ≥dbaseline
                                                                         ic radius defining a team’s fandom were included. The
                                                                         average happiness score of these tweets is then calculated
where N = |{i : di ≥ dbaseline }| is the number of                       to represent the sentiment of that local fanbase.
metropolitan areas at or beyond the baseline distance.
Metropolitan areas with di ≥ dbaseline are treated as
the baseline (background) region used to estimate typ-
ical non-local engagement. The fandom radius, Rfandom ,                          III.   RESULTS AND DISCUSSION
is then defined as the distance from the city center at
which normalized tweet activity falls below this baseline
level.                                                                            A.    Geographic Fandom Structure


                                                                         Calculating fandom radii provides insight into the geo-
         Rfandom = min{di : A(Mi ) ≤ Abaseline }                   (4)   graphic “reach” of each NFL team’s fanbase. Larger radii
                                                                         indicate a more geographically dispersed fanbase, while
This distance represents the spatial boundary beyond                     smaller radii indicate a more concentrated fanbase cen-
which engagement with the team is indistinguishable                      tered around the team’s home region.
from background interest. Table I provides examples
of the intermediate quantities for several teams, includ-                Fandom radii vary substantially across the league, rang-
ing the values of A(M1 ), k, dbaseline , N , Abaseline , and             ing from 121 kilometers for the Baltimore Ravens to 782
the resulting fandom radius Rfandom . These examples                     kilometers for the Seattle Seahawks (see Fig. A1). Teams
demonstrate how variation in baseline distance and activ-                such as the Seattle Seahawks and Minnesota Vikings have
ity levels leads to differences in the geographic reach of               the largest radii, suggesting fanbases that extend beyond
team fandoms. This methodology is applied separate-                      their home metropolitan areas. These teams also have
ly for each season from 2011 to 2014, as well as to the                  substantial geographic boundaries, namely the Pacific
aggregated data across all four seasons, producing both                  Ocean and Canada, contributing to their larger radii.
season specific and overall fandom radius estimates for                  In contrast, teams such as the Baltimore Ravens and
each NFL team.                                                           Washington Redskins exhibit smaller radii, indicating
                                                                         more geographically concentrated fanbases. We note that
After defining fandom regions, we analyze the sentiment                  the basic geographic constraints associated with nation-
of tweets associated with each fandom using the Hedo-                    al borders and oceans complicate interpretation of these
nometer [14]. The Hedonometer assigns happiness scores                   rankings.
to individual words based on human ratings of happiness.
Scores range from 1 to 9, where 1 represents very negative               The patterns we identify appear to reflect the geographic
sentiment and 9 represents very positive sentiment.                      distribution of NFL teams. Franchises located in regions
                                                                                                                       5




FIG. 1: Fandom radius map of NFL teams across the United States. Each circle represents the approximate
geographic reach of a team’s fanbase. Franchises located in regions with fewer nearby teams tend to have larger
fandom radii, as they serve as the primary team for fans across multiple states. Conversely, teams located in densely
populated regions with many nearby franchises tend to have smaller fandom radii due to competition for local
fanbases.


with fewer nearby teams tend to have larger fandom radii,     is defined as log10 (1/area). Each point represents a
as they serve as the primary team for fans across multiple    metropolitan statistical area with at least one tweet,
states. Conversely, teams located in densely populated        aggregated across all teams and seasons from 2011–2014.
regions with many nearby franchises tend to have smaller
fandom radii due to competition for local fanbases.           To quantify the relationship between these variables, we
                                                              estimate α in
The spatial distribution of these fandom regions is illus-
trated in Figure 1. The underlying tweet distributions                             ρteam ∝ ρα
                                                                                            fandom ,
and fitted fandom radii for each team is provided in
Appendix Figure A2. Together, these figures highlight         using Reduced Major Axis (RMA) regression. The RMA
significant overlap between several fandom regions, par-      slope is given by α = sign(r) σy /σx , where r is the Pear-
ticularly in the Midwest and Northeast. For example,          son correlation coefficient and σx , σy are the standard
teams located in close proximity, such as Oakland and         deviations of the respective variables.
San Francisco, show overlapping fandom regions, indi-
cating shared or competing fan engagement within the          This scaling relationship captures how fandom intensity
same geographic area.                                         varies with the spatial reach of metropolitan areas. We
                                                              find α = 0.53 and R2 = 0.64, indicating a moderate posi-
Additional analysis examined how fandom density               tive correlation. An alpha value less than 1 suggests that
scales with metropolitan area size. Figure 2 shows            fandom is relatively spread out, increasing more slowly
a comparison between fandom intensity and spatial             than would be expected under proportional scaling with
reach.    The horizontal axis, ρfandom , is defined as        spatial density. The observed value implies that fandom
log10 (fandom size/area), where fandom size is measured       is less spatially concentrated and extends beyond densely
as tweets per 100,000 residents. The vertical axis, ρteam ,   populated metropolitan areas.
6




                                                            FIG. 3: Average tweet volume per 15 minutes during
                                                            games by point differential. Tweet counts are
                                                            aggregated in 15 minute intervals from 3 hours before
FIG. 2: Log–log relationship between fandom density         kickoff to 4 hours after kickoff. Lines are colored by
and metropolitan area size. Four seasons of data for 32     game outcome: 1-3 points (Very Close), 4-7 points
teams were represented (∼ 1500 tweets per team per          (Close), 8-14 points (Comfortable), and 15+ points
season). A total of 19, 174 data points are included,       (Blowout).
with each point representing a
team–season–metropolitan area combination. The
horizontal axis, ρfandom , is                               the idea that fans become more attentive when the out-
log10 (tweets per 100k residents/area), and the vertical    come is uncertain. Interestingly, blowout games show
axis, ρteam , is log10 (1/area). The black line shows the   slightly higher average tweet volume during portions of
Reduced Major Axis (RMA) fit with slope α = 0.53.           the game. One possible explanation is that these games
The scaling relationship (α < 1) indicates that fandom      may include multiple scoring events or highlight worthy
intensity increases more slowly than spatial density,       plays that prompt online discussion even when the overall
consistent with a geographically dispersed fanbase.         outcome is less competitive. Note that the point differ-
                                                            ential used in this analysis reflects the final score margin,
                                                            rather than the margin at each moment in the game. As
                B.   In-Game Patterns                       a result, some games classified as blowouts may have been
                                                            competitive earlier before one team pulled away late.
                                                            Moving to emotional reactions, Figure 4 provides insight
To understand fan engagement in real time, we analyze       into the sentiment differences between tweets about win-
tweet activity for all NFL teams from three hours before    ning and losing teams throughout a game. The top panel
kickoff to four hours after kickoff on game day. Figure     shows word shift graphs for both the winning and losing
3 shows the average tweet activity for different types of   teams at three different stages of a game [23]. The bot-
game outcomes. The goal of this analysis is to determine    tom panel displays fan sentiment throughout a game for
whether fans are more engaged during close games com-       the eventual winning and losing teams.
pared to games where the outcome is relatively certain.
Across all teams, three key moments stand out: kick-        Sentiment for tweets referencing winning and losing
off, halftime, and game end. Tweet activity generally       teams is very similar before kickoff, and both measures
spikes at kickoff, dips during halftime (typically around   decline noticeably once the game begins. This pattern
100 minutes after kickoff), and reaches a larger peak at    likely reflects pre-game optimism from both fanbases, fol-
the conclusion of the game (roughly three hours after       lowed by more critical or emotional reactions once the
kickoff [22]).                                              game begins. Throughout the game, sentiment for the
                                                            eventual winning team remains slightly higher than that
For this analysis, games were grouped into four buckets:    of the losing team.
very close games, where the score difference is between
1 and 3 points (within a field goal of tying or winning),   Around the 100 minute mark, corresponding roughly to
close games, with a 4 to 7 point margin (within a touch-    halftime, sentiment increases slightly for both groups.
down), comfortable wins with margins between 8 and 14       This increase may occur because fans temporarily shift
points, and blowouts, where a team led by at least 15       discussion toward other NFL related topics or general
points.                                                     game commentary during the break in game play. After
                                                            halftime, sentiment begins to diverge more clearly. Senti-
Close games tend to spike around 150 minutes after kick-    ment associated with the winning team gradually increas-
off (around the fourth quarter), which is consistent with   es, while sentiment for the losing team remains relatively
                                                                                                                    7




FIG. 4: Comparison of word shifts and tweet sentiment for the eventual winning and losing teams during the game.
Panels (a)-(c) show word shifts at three time windows relative to kickoff: (a) 60 minutes before the game until 10
minutes after kickoff, (b) 70 minutes after kickoff until 120 minutes after kickoff, and (c) 160 minutes after kickoff
until 250 minutes after kickoff. Dark yellow bars represent positive words used more frequently by the winning team
and less frequently by the losing team, light blue bars represent negative words used less frequently by the winning
team and more frequently by the losing team, light yellow bars represent positive words used less frequently by the
winning team, and dark blue bars represent negative words used more frequently by the winning team. Panel (d)
shows the in-game sentiment trajectory for winning and losing teams (aggregated in 15-minute intervals) relative to
kickoff, with colored sections matching the corresponding word shift panels (a)–(c).


stable. This pattern suggests that fans of the winning       tions.
team increasingly express positive reactions as the out-
come becomes more certain, whereas fans of the losing        Pre-game tweets show similar sentiment, with the win-
team continue to express more neutral or negative emo-       ning team at 6.14 and the losing team at 6.09, reflect-
8

Team                   Radius (km)   Total Mentions   Mentions (Inside)   % Inside Radius   Happiness (Inside)   Happiness (Total)
Arizona Cardinals           411.50            2078                  203              9.77                 5.95                5.97
Atlanta Falcons             244.78            4047                1338              33.06                 5.95                5.95
Baltimore Ravens            121.17            4948                1653              33.41                 5.97                5.93
Buffalo Bills               229.57            3972                1586              39.93                 5.96                5.94
Carolina Panthers           192.10            3445                1095              31.79                 6.09                6.02
Chicago Bears               209.78            8052                3184              39.54                 5.81                5.86
Cincinnati Bengals          193.15            2884                1016              35.23                 5.99                5.98
Cleveland Browns            144.26            4691                1735              36.99                 5.95                5.90
Dallas Cowboys              368.69           12565                2876              22.89                 6.03                5.97
Denver Broncos              474.04            7088                1391              19.62                 6.08                6.04
Detroit Lions               189.24            5207                1454              27.92                 5.90                5.95
Green Bay Packers           209.61            8028                1633              20.34                 5.99                5.96
Houston Texans              213.10            4617                2241              48.54                 5.94                5.96
Indianapolis Colts          270.58            3854                1292              33.52                 6.10                6.04
Jacksonville Jaguars        218.16            1495                  529             35.38                 6.06                5.98
Kansas City Chiefs          403.40            4476                1978              44.19                 5.97                5.94
Miami Dolphins              310.20            3352                  851             25.39                 6.10                6.01
Minnesota Vikings           541.69            3720                1395              37.50                 5.94                5.98
New England Patriots        231.55            7800                2223              28.50                 5.98                5.96
New Orleans Saints          537.33            5027                1333              26.52                 6.11                6.03
New York Giants             166.41            6347                1993              31.40                 5.97                5.99
New York Jets               246.87            5418                2412              44.52                 5.88                5.88
Oakland Raiders             509.26            2984                  789             26.44                 5.99                5.96
Philadelphia Eagles         210.93            8359                3741              44.75                 5.93                5.95
Pittsburgh Steelers         279.76            7947                3070              38.63                 5.97                5.96
Seattle Seahawks            781.69            6160                2509              40.73                 6.08                6.05
San Francisco 49ers         311.85            8015                2696              33.64                 6.02                6.00
San Diego Chargers          420.35            3208                1191              37.13                 6.12                6.03
St. Louis Rams              170.58            2067                  343             16.59                 5.90                5.95
Tampa Bay Buccaneers        178.15            1127                  229             20.32                 5.83                5.93
Tennessee Titans            243.61            1995                  639             32.03                 5.85                5.90
Washington Redskins         127.89            4361                1426              32.70                 5.90                5.89


TABLE II: Geographic fandom radius and sentiment comparison for NFL teams. Each row reports the estimated
fandom radius (km), total tweet volume, the number and percentage of tweets originating within that radius, and
average Hedonometer sentiment scores inside the radius versus overall. Since our data is a 10% random sample, raw
counts in the Mentions columns should be multiplied by 10 to approximate the actual number of messages.


ing general excitement; common positive words include            subsequently experience an emotional rise beginning near
“game”, “ready”, “play”, and “fans.” During halftime,            the start of the fourth quarter and ending in triumph at
sentiment drops slightly to 5.86 for the winning team and        a sentiment slightly higher than the optimistic pre-game
5.80 for the losing team. By the end of the game, the dif-       excitement [24]. The losing team on the other hand expe-
ference is more pronounced, with the winning team at             riences Vonnegut’s “Tragedy” emotional arc, exemplified
6.12 and the losing team at 5.77. These differences are          by Romeo and Juliet, and finishing with a sentiment com-
driven by the greater use of positive words such as “win”,       parable to the saddest days for all of Twitter as mea-
“great”, and “victory” in tweets about winning teams, as         sured by the Hedonometer. Future work might explore
well as the more frequent use of negative words such as          the relationship between the shapes of individual game
“lose”, “bad”, and “horrible” for losing teams. The four         scores and fan experience [25].
color summary bars at the top of the graph indicate that
the dominant contributors to the overall difference are an
increase in positive language, followed by a decrease in
negative language in winning team tweets. Words going                             C.   Sentiment Variations
against this trend, namely relatively happy words used
less often in winning team tweets and relatively sad words
used more often in winning team tweets, are far less com-        In addition to comparing the sentiment of tweets from
mon.                                                             winning and losing teams, sentiment is analyzed for
                                                                 tweets posted within a team’s fandom radius compared
These results support a hypothesis popularized by Kurt           to all tweets posted. Table II summarizes tweet activity
Vonnegut that the stories we love to tell exhibit a small        and sentiment for each NFL team. Specifically, the table
handful of emotional arcs [24]. Fans of both teams begin         includes the total number of tweets associated with each
the game with optimism, posting tweets whose average             team, the number and percentage originating within the
happiness is on par with the best individual days for all of     fandom radius, and the average sentiment both within
Twitter as measured by the Hedonometer. As the game              the radius and across all tweets. Comparing these values
begins, fans of both winning and losing teams experi-            helps reveal whether fans located near a team’s geograph-
ence plummeting sentiment. Consistent with Vonnegut’s            ic fanbase express sentiment differently than the broader
“Man in a Hole” emotional arc, fans of winning teams             online audience.
                                                                                                                                9

Table II shows considerable variation across the league                                                Overall
in the percentage of tweets posted within a team’s fan-                                                Inside fandom radius
dom radius. For some teams, such as the Houston Tex-
ans, Kansas City Chiefs, and Philadelphia Eagles, over                   Seattle Seahawks
40% of tweets originate within this radius, suggesting a                   Denver Broncos
strong geographic concentration of fan activity. In con-                 Indianapolis Colts
trast, teams such as the Arizona Cardinals and St. Louis              New Orleans Saints
Rams have fewer than 20% of tweets within their radius,               San Diego Chargers
indicating that discussion of these teams is more geo-                   Carolina Panthers
graphically dispersed.                                                      Miami Dolphins
This variation is expected given how the fandom radius is             San Francisco 49ers
defined. The radius represents the geographic boundary                     New York Giants
within which fan engagement exceeds background levels,                  Cincinnati Bengals
rather than the full extent of the fanbase, and is inten-             Jacksonville Jaguars
tionally conservative. It is calculated as the distance at              Minnesota Vikings
which normalized tweet activity falls to baseline, captur-                 Dallas Cowboys
ing only the densest region of above background engage-                  Arizona Cardinals
ment. Consequently, a low percentage of tweets with-                       Houston Texans
in the radius does not indicate low overall fan activity,            New England Patriots
but rather reflects the broader spatial distribution of a               Green Bay Packers
team’s fans. In other words, teams with a low percentage                   Oakland Raiders
of tweets inside the radius may have many distant fans                 Pittsburgh Steelers
whose activity contributes to baseline levels, rather than                  St. Louis Rams
extending the radius itself.                                                   Detroit Lions
                                                                            Atlanta Falcons
Despite these differences in geographic concentration, the
average sentiment of tweets posted inside a fandom region              Philadelphia Eagles
compared to the overall sentiment remains relatively sim-               Kansas City Chiefs
ilar. This suggests that location is not a major factor                         Buffalo Bills
influencing sentiment variation in tweets. Fans tend to                  Baltimore Ravens
express similar tones when composing tweets regardless             Tampa Bay Buccaneers
of where they are located. The differences between senti-                Cleveland Browns
ment inside the fandom radius and overall sentiment are                   Tennessee Titans
generally small across teams, indicating that the emo-               Washington Redskins
tional tone of online discussions is relatively consistent                    New York Jets
across geographic regions.                                                   Chicago Bears

Figure 5 compares the average sentiment of tweets for
each NFL team within their fandom radius (filled circles)                                       5.8    5.9      6.0       6.1
with overall sentiment across all tweets (open circles).
                                                                                                      Happiness score
Sentiment scores for tweets inside fandom regions range
from approximately 5.81 to 6.12, while overall sentiment      FIG. 5: Comparison of happiness scores for each NFL
across all tweets spans a slightly narrower range of rough-   team. Each row connects two values with a bar: the
ly 5.86 to 6.05. In both groupings, the Chicago Bears         average happiness score of tweets posted inside the
consistently exhibit the lowest sentiment, whereas the        team’s fandom radius (filled circle) and the average
highest sentiment is observed for the San Diego Charg-        happiness score of all tweets mentioning the team,
ers within fandom regions and the Seattle Seahawks            regardless of location (open circle). Teams are sorted by
across all tweets. The Spearman correlation between fan-      overall happiness score.
dom region sentiment and overall sentiment is ρ = 0.85
(p < 0.001), indicating a strong positive relationship.
The close similarity in sentiment patterns between the
two plots indicates that, for most teams, the geograph-       the fandom radius for the San Diego Chargers and the
ic location of the fan has little influence on the overall    Chicago Bears. Positive words such as “win,” “game,”
emotional tone of tweets.                                     and “great” appear less frequently in Bears tweets, while
                                                              negative words such as “bad” and “down” appear more
Figure 6 shows two word shift graphs comparing the lan-       frequently, contributing to the lower sentiment score
guage used by the happiest and saddest teams, both            for Bears tweets. The interpretation of some words
within their fandom radius and across all tweets [23].        is less straightforward; for example, the word “down”
The graph on the left compares tweets written inside          may refer to a football down rather than negative sen-
10




                                                            FIG. 7: Relationship between average team win
                                                            percentage (2011–2014) and average tweet sentiment.
                                                            Each point represents an NFL team, with a regression
                                                            line indicating the overall trend.


FIG. 6: Comparison of word shifts for the happiest and      predictive utility in estimating tweet sentiment. Figure 7
saddest teams, inside the fandom radius and across all      compares each team’s average sentiment score from 2011
tweets [23]. (a) Tweets written inside the fandom           to 2014 with their average win percentage over the same
radius, comparing the happiest team (San Diego              period. The scatter plot shows a weak positive corre-
Chargers) and saddest team (Chicago Bears). (b) All         lation between winning percentage and sentiment, indi-
tweets posted, comparing the happiest team (Seattle         cating that teams with higher win percentages tend to
Seahawks) and saddest team (Chicago Bears). Light           have slightly higher sentiment scores. A linear regression
yellow bars represent positive words used more              line illustrates this upward trend, and the Pearson cor-
frequently by the happiest team and less frequently by      relation between win percentage and sentiment score is
the saddest team. Dark blue bars represent negative         0.33. This finding suggests that while winning is asso-
words used more frequently by the saddest team and          ciated with positive tweet sentiment, team performance
less frequently by the happiest team. Dark yellow bars      alone does not fully explain observed sentiment differ-
represent positive words used more frequently by the        ences across teams. Other factors, such as game context,
saddest team, while light blue bars represent negative      geographic variation in fanbases, team culture, and fan
words used less frequently by the saddest team and          expectations, may also influence how fans express senti-
more frequently by the happiest team.                       ment on Twitter.


timent depending on context. Interestingly, the word                          IV.   DISCUSSION
“play” appears more frequently in Bears tweets and less
frequently in Chargers tweets, while the word “never”
appears less frequently in Bears tweets and more fre-       Using Twitter data to estimate fandom locations and
quently in Chargers tweets.                                 analyze fan sentiment provides a new perspective on
                                                            social media engagement among NFL fans. Our anal-
The graph on the right compares overall tweets for the      ysis reveals substantial variation in fandom radii across
Seattle Seahawks and the Chicago Bears. Bears tweets        the league. Teams located in regions without nearby
contain positive words such as “game,” “great,” and         NFL teams tend to have larger fandom radii, while teams
“super” less frequently than Seahawks tweets, which con-    located in dense clusters of franchises often have smaller,
tributes to the lower overall sentiment score. Bears        overlapping radii. This research also provides insight into
tweets also include more negative words such as “bad,”      the sentiment of different fandoms and allowed for the
“worst,” “lose,” “fired,” and “suck,” further lowering      quantification of relatively “happy” and “sad” fanbases.
their sentiment relative to Seahawks tweets. Overall,       Sentiment varied across teams, and while the range of
these word shifts provide insight into the differences in   scores differed slightly depending on whether sentiment
sentiment between fandoms by highlighting the relative      is calculated overall or only within the fandom radius,
frequency of positive and negative game related language.   consistent groupings of happier, neutral, and less happy
                                                            teams emerged.
Another component of this analysis examined whether a
team’s record, measured by winning percentage, offered      Examining tweeting patterns during games also provid-
                                                                                                                         11

ed insight into how fans respond to game events. Tweet         ter users. Many fans may not use Twitter to discuss
activity tended to spike shortly after kickoff and again       sports or may not engage in real-time conversations dur-
toward the end of games, reflecting moments of height-         ing games due to factors such as age, internet access,
ened fan attention. Winning teams also generated slight-       or cultural preferences. The Hedonometer also evaluates
ly more tweets than losing teams, suggesting that fans         words individually, which can miss contextual meaning
of losing teams may be less inclined to share reactions        such as sarcasm or football specific terminology. Fur-
online. Sentiment differences between winning and los-         thermore, tweets were collected using specific game relat-
ing teams were especially visible near the end of games,       ed hashtags, which excludes tweets that discuss games
which aligns with expectations that fans of winning            without hashtags, use alternative hashtags, or contain
teams are more likely to express positive reactions, often     misspellings.
using celebratory language.
                                                               Future research could expand this work by examining
                                                               how fans react to different types of games. One poten-
Social media platforms allow fans to react to games in         tial direction is to compare pre-game betting odds and
real time regardless of their geographic location. The         point spreads with tweet sentiment to determine whether
results of this research support the idea that fan emotion     fan sentiment reflects expectations about which team
on Twitter is driven more strongly by in game events           is likely to win. Additional game level analysis could
and final outcomes than by geographic location. Social         also examine how sentiment changes in response to spe-
media sentiment also has the potential to help measure         cific scoring events during games to better understand
fan engagement in real time. Geographic engagement             which moments generate the strongest emotional reac-
patterns can help teams identify the difference between        tions among fans. Social media data could further be
local and more widely distributed fanbases. Sentiment          used to identify which game features, such as close scores,
analysis can also provide insight into fan reactions to        impressive plays, or star player performance, drive the
games, players, coaching decisions, and officiating deci-      highest levels of attention and engagement.
sions. These data could complement traditional measures
of fan engagement such as television ratings and stadium
attendance.
                                                                              ACKNOWLEDGMENTS

This study has several limitations. The analysis is lim-
ited to the seasons with the most available Twitter            The authors are grateful for support from the Nation-
data (2011–2014) and only includes a 10% sample of             al Science Foundation (Award #2242829), the Mas-
tweets. Additionally, the analysis relied only on geolo-       sachusetts Mutual Life Insurance Company, and an
cated tweets, which represent a small subset of Twit-          anonymous philanthropic donor.




 [1] K. Khanna, Social Media in Sports Drives Powerful          [9] L. R. Smith, A. Pegoraro, and S. A. Cruikshank, Journal
     Fan Engagement, https://aidastory.com/social-media-            of Broadcasting & Electronic Media 63, 94 (2019).
     in-sports-drives-powerful-fan-engagement/ (2025).         [10] K. R. N. Reifurth, M. J. Bernthal, K. Ballouli, and
 [2] K. Young, Why the Second Screen in Sports is Social,           D. Collins, Sport Marketing Quarterly 28, 195 (2019).
     https://wearesocial.com/us/blog/2017/09/second-scree      [11] F. Chierichetti, J. Kleinberg, R. Kumar, M. Mahdian,
     n-sports-social/ (2017).                                       and S. Pandey, Proceedings of the International AAAI
 [3] E. Green-Moore, The Role of Social Media Interaction           Conference on Web and Social Media 8, 51 (2014).
     in Sports on X, https://socialtrend.co.uk/latest-         [12] K. Linnell, M. Arnold, T. Alshaabi, T. McAndrew,
     news/sports-industry-social-media-engagement-on-x/             J. Lim, P. S. Dodds, and C. M. Danforth, Journal of
     (2024).                                                        Big Data 8, 121 (2021).
 [4] D. Purdum, The rise of gambling twitter: Social media     [13] D. Corney, C. Martin, and A. Göker, in Advances in
     and the popularity of sports betting, ESPN (2022).             Information Retrieval , Lecture Notes in Computer Sci-
 [5] M. V. Arnold, D. R. Dewhurst, T. Alshaabi, J. R. Minot,        ence, Vol. 8416, edited by M. de Rijke, T. Kenter, A. P.
     J. L. Adams, C. M. Danforth, and P. S. Dodds, PLOS             de Vries, C. Zhai, F. de Jong, K. Radinsky, and K. Hof-
     ONE 16, 1 (2021).                                              mann (Springer, 2014) pp. 449–454.
 [6] T. Sakaki, M. Okazaki, and Y. Matsuo, in Proceedings of   [14] P. S. Dodds, K. D. Harris, I. M. Kloumann, C. A. Bliss,
     the 19th International Conference on World Wide Web,           and C. M. Danforth, PLoS ONE 6, e26752 (2011).
     WWW ’10 (Association for Computing Machinery, New         [15] A. J. Reagan, L. Mitchell, D. Kiley, C. M. Danforth, and
     York, NY, USA, 2010) p. 851–860.                               P. S. Dodds, EPJ Data Science 5, 31 (2016).
 [7] C.-S. Einsle, G. Escalera-Izquierdo, and J. Garcı́a-      [16] T. Alshaabi, J. L. Adams, M. V. Arnold, J. R. Minot,
     Fernández, Communication & Society 36, 133 (2023).            D. R. Dewhurst, A. J. Reagan, C. M. Danforth, and
 [8] Y. Lee and S. Na, Communication & Sport 12, 908                P. S. Dodds, Science Advances 7, 10.1126/sciadv.abe6534
     (2024).                                                        (2021).
12

[17] H. H. Wu, R. J. Gallagher, T. Alshaabi, J. L. Adams,
     J. R. Minot, M. V. Arnold, B. F. Welles, R. Harp, P. S.
     Dodds, and C. M. Danforth, PLOS ONE 18, e0279225
     (2023).
[18] M. Weaving, T. Alshaabi, M. V. Arnold, K. Blake, C. M.
     Danforth, P. S. Dodds, N. Haslam, and C. Fine, Scientific
     Reports 13, 5266 (2023).
[19] M. I. Fudolig, T. Alshaabi, M. V. Arnold, C. M. Dan-
     forth, and P. S. Dodds, Applied Network Science 7, 9
     (2022).
[20] T. Alshaabi, M. V. Arnold, J. R. Minot, J. L. Adams,
     D. R. Dewhurst, A. J. Reagan, R. Muhamad, C. M. Dan-
     forth, and P. S. Dodds, PLOS ONE 16, e0244476 (2021).
[21] A. M. Stupinski, T. Alshaabi, M. V. Arnold, J. L. Adams,
     J. R. Minot, M. Price, P. S. Dodds, and C. M. Danforth,
     JMIR Ment Health 9, e33685 (2022).
[22] A. Kennedy, How long is a football game? Average
     length of NFL games, NCAA games, and the Super
     Bowl, https://www.profootballnetwork.com/how-long-
     is-a-football-game-breaking-down-the-time-between-the-
     first-and-last-whistle/ (2025).
[23] R. J. Gallagher, M. R. Frank, L. Mitchell, A. J. Schwartz,
     A. J. Reagan, C. M. Danforth, and P. S. Dodds, EPJ
     Data Science 10, 4 (2021).
[24] David Comberg, Kurt Vonnegut on the Shapes of Stories
     (2010).
[25] D. P. Kiley, A. J. Reagan, L. Mitchell, C. M. Danforth,
     and P. S. Dodds, Physical Review E 93, 052314 (2016).
                                                                                                  A1

                                  Appendix A: Additional Tables and Figures


                        Team                 Home City         Hashtags
                        Arizona Cardinals    Phoenix, AZ       #ArizonaCardinals, #Cardinals
                        Atlanta Falcons      Atlanta, GA       #AtlantaFalcons, #Falcons
                        Baltimore Ravens     Baltimore, MD     #BaltimoreRavens, #Ravens
                        Buffalo Bills        Buffalo, NY       #BuffaloBills, #Bills
                        Carolina Panthers    Charlotte, NC     #CarolinaPanthers, #Panthers
                        Chicago Bears        Chicago, IL       #ChicagoBears, #Bears
                        Cincinnati Bengals   Cincinnati, OH    #CincinnatiBengals, #Bengals
                        Cleveland Browns     Cleveland, OH     #ClevelandBrowns, #Browns
                        Dallas Cowboys       Dallas, TX        #DallasCowboys, #Cowboys
                        Denver Broncos       Denver, CO        #DenverBroncos, #Broncos
                        Detroit Lions        Detroit, MI       #DetroitLions, #Lions
                        Green Bay Packers    Green Bay, WI     #GreenBayPackers, #Packers
                        Houston Texans       Houston, TX       #HoustonTexans, #Texans
                        Indianapolis Colts   Indianapolis, IN  #IndianapolisColts, #Colts
                        Jacksonville Jaguars Jacksonville, FL  #JacksonvilleJaguars, #Jaguars
                        Kansas City Chiefs   Kansas City, MO #KansasCityChiefs, #Chiefs
                        Miami Dolphins       Miami, FL         #MiamiDolphins, #Dolphins
                        Minnesota Vikings    Minneapolis, MN #MinnesotaVikings, #Vikings
                        New England Patriots Boston, MA        #NewEnglandPatriots, #Patriots
                        New Orleans Saints   New Orleans, LA #NewOrleansSaints, #Saints
                        New York Giants      New York, NY      #NewYorkGiants, #Giants
                        New York Jets        New York, NY      #NewYorkJets, #Jets
                        Oakland Raiders      Oakland, CA       #OaklandRaiders, #Raiders
                        Philadelphia Eagles  Philadelphia, PA #PhiladelphiaEagles, #Eagles
                        Pittsburgh Steelers  Pittsburgh, PA    #PittsburghSteelers, #Steelers
                        Seattle Seahawks     Seattle, WA       #SeattleSeahawks, #Seahawks
                        San Francisco 49ers  San Francisco, CA #SanFrancisco49ers, #Niners
                        San Diego Chargers   San Diego, CA     #SanDiegoChargers, #Chargers
                        St. Louis Rams       St. Louis, MO     #StLouisRams, #Rams
                        Tampa Bay Buccaneers Tampa, FL         #TampaBayBuccaneers, #Buccaneers
                        Tennessee Titans     Nashville, TN     #TennesseeTitans, #Titans
                        Washington Redskins  Washington, D.C. #WashingtonRedskins, #Redskins

TABLE A1: NFL teams, their home cities, and associated hashtags used for tweet querying.




                                                   Removed Words
                                                   cowboys
                                                   redskins
                                                   cousins
                                                   washington
                                                   eagles
                                                   lynch
                                                   saints
                                                   bills
                                                   love
                                                   birds
                                                   fly
                                                   eagle
                                                   sea
                                                   miami
                                                   sun
                                                   beach
                                                   rivers
                                                   luck
                                                   golden
                                                   high
                                                   beast

TABLE A2: Words removed from tweets to prevent bias in sentiment analysis.
A2




FIG. A1: Estimated fandom radius for each NFL team calculated by using geotagged Twitter activity. The radius
reflects the geographic distance required to capture the majority of fan tweets associated with a team, with larger
values indicating more geographically dispersed fanbases.
                                                                                                                   A3




FIG. A2: Estimated fandom radii and geographic tweet activity for all 32 NFL teams. Each team’s home city is
marked with a red dot and its fandom radius is shown as a red circle. Blue dots indicate tweet activity in metro
areas, with larger dots corresponding to higher tweet volume per 100,000 residents.
