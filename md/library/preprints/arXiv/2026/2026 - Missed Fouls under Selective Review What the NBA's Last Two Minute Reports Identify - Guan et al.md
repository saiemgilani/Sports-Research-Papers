<!-- source: library/preprints/arXiv/2026/2026 - Missed Fouls under Selective Review What the NBA's Last Two Minute Reports Identify - Guan et al.pdf -->
<!-- item: https://arxiv.org/abs/2611.39689 -->
<!-- authors: Tianyu Guan, Yang Zhou -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-01; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Missed Fouls under Selective Review: What the NBA's Last Two Minute Reports Identify

                                                                     Missed Fouls under Selective Review:
                                                                   What the NBA’s Last Two Minute Reports Identify

                                                                               Tianyu Guan∗               Yang Zhou†



                                                                                              Abstract
arXiv:2611.39689v1 [stat.AP] 29 Nov 2026




                                                          The NBA’s Last Two Minute reports review every call in the closing minutes of close
                                                     games but list only the non-calls their reviewers judge material, so missed fouls are seen
                                                     selectively. In 2015-16, to our knowledge the only season with public player tracking,
                                                     reports and tracking overlap on 223 games, with 170 listed missed calls. First, the report
                                                     counts alone bound the share of true fouls called, as the league grades them: at most
                                                     about 78 % (0.777 [0.744, 0.806]), however complete the listing is (exploratory). Second, if
                                                     every missed foul is listed, the propensity of a true foul to be called is identified. In the
                                                     registered analysis it rises with a calling score from pre-whistle geometry (logit slope 0.390
                                                     [0.220, 0.577]), provided completeness does not fall and relative retention does not rise with
                                                     the score; exploratory checks place part of the rise between foul types, and within types
                                                     it is suggested, not established. Third, a pre-registered test found no strong separation
                                                     of listed missed fouls from listed correct non-calls by that score (area under the ROC
                                                     curve 0.469 [0.415, 0.526]); it concerns ranking among the plays the reviewers chose to
                                                     list. Completeness and transport beyond the review scope are not identified and enter as
                                                     bounds and tipping points.

                                           Keywords. verification bias; partial identification; selective labels; player tracking; officiating;
                                           pre-registration.


                                           1        Introduction
                                           A foul in basketball is decided three times: on the floor, in real time and from one angle; after
                                           a close game, when the league reviews on video every call and the material non-calls of the
                                           closing minutes and publishes an assessment of each; and in advance, by the rulebook. An
                                           incorrect call can be seen and argued about, whereas a missed foul is invisible on the floor and
                                           in the play-by-play. We compare the floor with the league’s review and use the rulebook only
                                           to define the rule predicates of Section 5.1.
                                                   We ask what an official review that covers only some decisions can tell us about them, with
                                           the missed call as the case. Calls are observed for every contact; correctness only for the contacts
                                           the league reviewed: all calls, but only the non-calls its reviewers find material, and only
                                           inside a review scope (Section 2.1). A model trained on the listed plays inherits the reviewers’
                                               ∗
                                                Department of Mathematics and Statistics, York University, Toronto, Canada, and TY Sports Analytics
                                           Inc., Canada. ORCID 0009-0006-7268-7966. Corresponding author: tguan@yorku.ca.
                                              †
                                                TY Sports Analytics Inc., Canada. ORCID 0000-0001-9057-6713. yangzhou@tysportsanalytics.com.


                                                                                                   1
selection of non-calls. The structure is outcome misclassification under selective verification,
close to verification bias in diagnostic testing (Begg and Greenes, 1983), positive–unlabeled
learning (Bekker et al., 2019) and selective labels (Lakkaraju et al., 2017); the identification
argument of Section 4 is elementary in that literature. What is specific here is a review that
lists every call, and the measured ways in which the review leaks into tracking-derived data
(Section 7.3). We take the league’s assessment as the outcome: a true foul is a contact (a
proximity segment of an offence–defence pair; Section 5.1) that the review graded, or would
have graded, as a foul. Whether the assessments are right by the rule is a separate question
(Section 4.6).
    The paper makes three points. First, a bound from the report counts. Because the
completeness of the listing is at most 1, the reports’ own counts bound the share of true fouls
called, with no tracking, model or complete listing: at most about 78 % in the review scope
(Section 3). This is the worst-case bound of a review that verifies every positive decision
(Kosinski and Barnhart, 2003b); it is usable here because the league verifies every call. Second,
what the review identifies. Under completeness (every uncalled true foul inside the review
scope is listed as a missed call), the listed true fouls are all the true fouls, so the propensity of
a true foul to be called is identified from them alone, whatever rule selects the listed non-fouls;
because every call is listed, the prevalence of fouls and the false-call rate are identified too
(Section 4). In the registered analysis this propensity rises with the calling score (logit slope
0.390 [0.220, 0.577]); the observed called share runs from about 0.6 in the lowest eighth of the
score to about 0.9 in the highest (Figure 2), and part of the rise lies between foul types; within
types it is suggested, not established (exploratory; Section 5.4). The programme does not
guarantee completeness. We treat it as a baseline, give each conclusion the weakest premise
about the listing it needs, and report the rest as bounds and tipping points (Manski, 2003).
Third, what a test inside the listed sample answers. By its pre-registered criterion, a calling
score from pre-whistle geometry and game context shows no strong directional separation of
the listed missed fouls from the listed correct non-calls (area under the ROC curve, AUC,
0.469 [0.415, 0.526]). The result concerns ranking among the plays the reviewers chose to
list, not whether the score carries information about fouling; under complete listing the data
answer that question directly, under a proportional-selection scenario, in which missed fouls
are listed in proportion to non-fouls at the same score, they cannot (Sections 4.5 and 5.5). We
recognised this distinction only after registration. The body follows the order of the registered
plan, with the test (Section 5.3) before the propensity (Section 5.4).
    We use the one season, 2015-16, in which, to our knowledge, public player tracking at
25 Hz overlaps the league’s published assessments: 223 games, 2,317 contact-foul plays of
the reports and 170 listed missed calls, of which 109 enter the registered tests as analysed
records and 105 the propensity and the registered level as proximity segments. The tracking
ends on 23 January 2016, so every estimate that joins the tracking to the reports describes
the October–January reports; comparisons across months and seasons use the reports alone.
Players are points on the court plane, without limbs or height, and the officials are not tracked,
so every rule condition is a proxy. Beyond the three points, the study gives, to our knowledge,
the first segment-level alignment of public tracking, play-by-play and the league’s assessments,


                                                 2
and catalogues eight mechanisms by which a review leaks into sensor-derived features, quality
rules or sampling frames (Section 7.3; supplement, Section S4).
    Registered and exploratory. We registered the analysis plan on the Open Science Framework
on 2026-10-01 (osf.io/sr243; Appendix A) and ran the registered analyses with the archived
code; Appendix A records one narrowed reading of the main test and the sign convention of a
transport parameter taken from the code. The plan was written after the pilot (supplement,
Section S12) and before any relation between a tracking feature and a league assessment
was computed on non-pilot plays; the registered document discloses what had been seen
and what was adjusted on that basis (supplement, Section S7.1). A second plan, for the
follow-up of Section 5.7, was registered the same day (osf.io/hnzdc), after the results of the
first were known; it has one reporting deviation (Appendix A). Both registrations are under
embargo until 2028-10-01; referees can read them through the anonymised view-only links
above. Everything added after the results were known is labelled exploratory. Table 6 grades
the principal empirical results: confirmatory, a registered analysis with a registered decision
rule; registered, descriptive, a registered analysis reported without one; and exploratory.
    We make no claim about any player’s intent and none about any official: officials’ names
are removed when the data are read, no official-level quantity is estimated, and the released
tables add no official-level information to what is public.


2     The review and the observation mechanism
2.1    The Last Two Minute reports
The programme began in March 2015. For close games the league publishes an assessment of
the officiating in the last two minutes of the fourth period and, in 2015-16, of each overtime
period: games “. . . which were within five points at the two-minute mark (and during overtime,
where applicable)” (National Basketball Association, 2016b). Every game within 5 points at
2:00 of the fourth period or an overtime has a report (406); the other 4 of the 410 reports are
games 6–10 points apart at 2:00 that came within 3 later, added at the league’s discretion
(supplement, Section S2.1). A report lists every call in that span and the non-calls the reviewers
consider material, “material plays directly related to the outcome of a possession” (National
Basketball Association, 2016c), in practice the “more obvious or noticeable plays, those deemed
controversial or being talked about” (National Basketball Association, 2016a): a qualitative
criterion of materiality and salience that does not fix the probability that a given non-call is
listed. Each play receives a comment and one of four assessments, correct call (CC), incorrect
call (IC), correct non-call (CNC) or incorrect non-call (INC), marked incorrect only on “clear
and conclusive” video evidence (National Basketball Association, n.d.), by the league’s senior
officiating management after the game, with several camera angles and knowledge of the
outcome. We call them the league assessment: the most authoritative public verdict on an
officiating decision, but a verdict rather than a measurement. Criterion, coverage and practice
have changed since 2015-16 (supplement, Sections S2.1 and S14), and within 2015-16 itself
(Section 6).


                                                3
2.2   Related work
Economic studies of officiating have mostly used box-score foul counts and outcomes (Price
et al., 2012; Price and Wolfers, 2010; Rodenberg, 2011). The reports opened a play-level
route: Deutscher (2015), Gong (2022), Pelechrinis (2023), Mocan and Osborne-Christenson
(2024), Belasen et al. (2025) and Sabag et al. (2026) study bias, home advantage, betting lines
and coverage areas, and Tu (2026) models the probability that a listed non-call is a missed
call (supplement, Section S2.5). All take the play as the unit and the league’s assessment as
the standard of correctness; we make this premise explicit. Work on NBA optical tracking
concerns possession value and defence (Cervone et al., 2016; Franks et al., 2015), with Bunker
et al. (2025) on the public 2015-16 release; DeepHoops (Sicilia et al., 2019) predicts fouls from
trajectories and soccer fouls have been classified from multi-view video (Held et al., 2023),
but neither relates a call to a review of it. In baseball the tracking itself judges the umpire
(Deshpande and Wyner, 2017; Hunter, 2018); a foul cannot be judged from centroids, so the
league’s review is the only source of correctness.
   The review observes decisions on all units and correctness on a subset that includes every
positive decision and some negative ones. Its relatives, tabulated in the supplement (Section
S1), are verification-bias methods for diagnostic tests (Alonzo and Pepe, 2005; Begg and
Greenes, 1983; Pepe, 2003; Zhou, 1998), two-phase designs (Breslow and Cain, 1988; Neyman,
1938), positive–unlabeled learning (Elkan and Noto, 2008; Bekker et al., 2019; survey: Bekker
and Davis, 2020), selective labels (Kleinberg et al., 2018; Lakkaraju et al., 2017) and trusted-
subset corrections of noisy labels (Hendrycks et al., 2018). Non-ignorable verification is handled
by selection models with sensitivity parameters or parametric models of verification (Fluss
et al., 2009; Kosinski and Barnhart, 2003a; Liu and Zhou, 2010; Rotnitzky et al., 2006), and
verifying only the positives identifies relative but not absolute sensitivity (Pepe and Alonzo,
2001). Here every positive decision is verified and, under completeness, every missed one is
listed, so the propensity is identified without a model for the verification of negatives, as in the
empirical sensitivity of cancer screening (Day, 1985); the selection of negatives enters through
completeness and tipping points, in the spirit of Rotnitzky et al. (2006).

2.3   Data, linkage and samples
Sources. The 2015-16 regular season is, to our knowledge, the only NBA season whose optical
tracking became public (linouk23, 2016): 636 archived games played between 2015-10-27 and
2016-01-23, of which 631 parse, with the court-plane coordinates of the ten players and the ball
at 25 Hz; the officials’ positions are not public. The play-by-play (sumitrodatta, 2022) records
every foul with its sub-type and players. The assessments come from the community table
of the reports in the repository atlhawksfanatic/L2M (atlhawksfanatic, 2025) at commit
330ab64a (MIT License; Appendix B), checked by hand and by the match rate of called fouls.
The rule predicates follow the Official Rules of the National Basketball Association, 2015–2016
edition (National Basketball Association, 2015), quoted by rule, section and page. Officials’
names are stripped when a file is read.
   Linkage. Called plays (CC, IC) are matched to a play-by-play foul in the same game and


                                                 4
period, within 2 s of the report’s clock, with the same fouling player; 99.1 % of the season’s
1,915 called fouls match. Non-called plays (CNC, INC) are located in the tracking by searching
the running-clock frames within [t − 1 s, t + 2 s] of the reported clock t for the two named
players and anchoring on their closest approach. Among usable rows, 88.7 % of CC, 87.3 % of
CNC, 82.1 % of INC and 95 % of IC plays link to a proximity segment (supplement, Sections
S2 and S10.2).
   Samples. Table 1 follows the season’s reports down to the registered analyses. The 223
intersection games have a report and a non-empty tracking archive and hold 2,317 contact-foul
rows once the non-contact fouls, eight other fouls and the rows the report text types as take
fouls are removed. Take fouls are a category of both the reports and the play-by-play; they
arise in end-game fouling situations, which we define by the score, the clock and the team-foul
state, never by an inference of intent (supplement, Section S9.3). Of these, 1,998 are usable
(at least half of the 2 s before the play tracked); 1,704 of these link to a proximity segment
and are not among the 50 pilot plays examined before registration (supplement, Section S12);
setting aside 12 that share their segment with a take foul leaves 1,692 analysed records.

                     Table 1: From the season’s reports to the analysed records.

 Step                                                            Count
 Games with a public tracking archive                            636 (631 parse; 4 empty, 1
                                                                 unreadable)
 Games with a report, 2015-16 regular season                     410
 . . . in the tracking date range                                231
 . . . with a tracking archive                                   225 (6 missing)
 . . . with a non-empty archive (intersection)                   223
 Assessed plays in the 223 games (non-blank assessment)          3,153 (3,050)
 . . . foul rows                                                 2,738
 . . . after removing take fouls (381), non-contact fouls (32)   2,317 contact-foul rows (2,283
 and other fouls (8)                                             assessed: CC 591, IC 47, INC 170,
                                                                 CNC 1,475)
 . . . with ≥ 0.5 pre-play tracking coverage (usable)            1,998
 . . . linked to a proximity segment, pilot plays excluded       1,704: INC 109 / CNC 1,104 / CC
 (confirmatory sample)                                           453 / IC 38
 . . . after setting aside the 12 plays linked to a take foul    1,692: INC 109 / CNC 1,101 / CC
 (analysed records)                                              445 / IC 37
 Sensitivity sample (usable, linked or not, pilot excluded)      1,948



2.4     Variables and units
Table 2 states the variables and units. D records whether a contact was called and YL the
league’s assessment, whether the league would grade the contact a foul had it reviewed it; the
assessment categories are the cells of (D, YL ): CC (1, 1), IC (1, 0), CNC (0, 0), INC (0, 1). W
is the review scope: in a game with a report, the last two minutes of the fourth period and
every overtime period. A true foul has YL = 1; a missed call is an INC play, a missed foul any
uncalled true foul, listed or not. Figure 1 shows the structure: entry into the scope is a known
function of the game, every call inside it is listed, and non-calls are listed by an unrecorded
judgement of materiality.


                                                    5
         Table 2: Variables, the quantities built from them, and the three units of
         count, with what is observed or identified. x is the pre-whistle geometry and
         context of a segment (Section 5.1). The estimands with their reporting devices
         are in the supplement (Table S3).

Symbol or unit           Meaning                                       Observed or identified
D                        Called on the floor                           Observed on every segment
YL                       The league’s assessment: a foul as the        On listed plays; on unlisted
                         league grades it                              segments only through
                                                                       completeness (Section 4.1)
Y∗                       A foul by the rule                            Never (Section 4.6)
V                        Listed in a report                            Observed; every call inside
                                                                       W is listed
R                        Retained by the project: usable, linked,      Observed, by assessment
                         not a pilot play                              (Section 4.2)
L                        A listed play linked to a detected            Observed for listed plays
                         segment                                       (Section 2.3)
W                        The review scope (below)                      Known for every segment
z                        The calling score, logit p̂(x)                Out of fold on every
                                                                       segment (Section 5.1)
Calling probability      P (D = 1 | x)                                 Yes; cross-fitted model on
p(x)                                                                   all proximity segments
                                                                       (Section 5.1)
Calling propensity       P (D = 1 | YL = 1, x), inside W               The counts bound the
                                                                                          play
e(x)                                                                   play-level share ηW
                                                                       (Section 3); e(z) is
                                                                       estimated under the
                                                                       assumptions of Section 4
Prevalence π(x) and      P (YL = 1 | x) and P (D = 1 | YL = 0, x),     Under completeness
false-call rate f (x)    inside W                                      (Section 4.2)
Completeness κ(x)        P (V = 1 | D = 0, YL = 1, x, W );             No: grids and tipping
and transport δ          logit ein − logit eout                        points (Section 4.3)
Unit: play               A row of a report; in the review scope of     The count bound
                         the 223 games, 591 CC, 47 IC, 170 INC         (Section 3); the registered
                         and 1,475 CNC                                 tests count analysed
                                                                       records, plays retained by
                                                                       the project
Unit: detected           A proximity segment of an                     The prevalence and the
segment                  offence–defence pair; 24,513 in the review    listing models; the
                         scope, 24,393 after removing the 120 that     registered propensity fits on
                         the reports list as take or other fouls, of   the 24,513 plus nine
                         which 508 are called                          (Sections 4 and 5)
Unit: augmented          24,393 matched segments plus each call        The segment-level levels
segment                  or miss not linked to a matched segment       (supplement, Table S45)
                         (124 CC, 9 IC, 45 INC) as one: 24,571;
                         no CNC added




                                                6
                                                                                 CC (YL = 1) 1,123
                                                            Called (D = 1)
                                                             all reviewed
                   All proximity     Report games:                                IC (YL = 0) 93
                    segments         last 2:00 of Q4
                  (whole game)       + all overtime
                 call D observed   (review scope W)
                                                                                 INC (YL = 1) 406
                                                           Not called (D = 0)
                                                              reviewed if
                                                                material        CNC (YL = 0) 2,955




                                                                Not reviewed: YL unobserved
                                                            (outside W, or non-material non-calls)




           Figure 1: The review structure. Every contact in a game is either called (D =
           1) or not (D = 0), and D is observed for all of them. Inside the review scope
           W every call is assessed as correct (CC, YL = 1) or incorrect (IC, YL = 0); of
           the non-calls, only those the reviewers judge material are assessed, as missed
           calls (INC, YL = 1) or correct non-calls (CNC, YL = 0). Hatched: observed
           only through the reviewers’ selection; cross-hatched: unobserved (outside W,
           or non-calls the reviewers do not list). Counts: the 2015-16 regular season’s
           assessed contact fouls in the 410 report games (take fouls and unassessed plays
           removed); in the 223 games with tracking: 591 / 47 / 170 / 1,475 (Table 1).
           The calling propensity e(x) = P (D = 1 | YL = 1, x) is identified from CC and
           INC alone if every missed foul in W is listed.


3    A bound from the report counts
Of all true-foul plays in the review scope of the 223 intersection games (October–January),
listed or not, the report counts put the called share at about 78 % at most. The bound refers
to the contact-foul plays of the reports as filtered here, not to NBA fouls in general; it was
computed after registration and is exploratory.
    The count. In the intersection games the reports list 591 correct calls, 47 incorrect calls and
170 missed calls among the assessed contact fouls of the review scope. Of the 34 contact-foul
plays listed without an assessment, 3 have a play-by-play foul by the named player within 3 s;
for two of them that foul is also the foul of a correct call listed for the same player at (nearly)
the same clock, so the play-by-play check below counts only one as an unassessed call (its
second unassessed row is a take foul). The called share of listed true-foul plays is 591/(591
+ 170) = 0.777 [0.744, 0.806] (2,000 game-cluster resamples). It is exact for the listed plays
and, under complete listing, for all true-foul plays. The interval is the sampling interval of
the bound statistic, not a two-sided identified interval; as an estimate for games like these
                                                                            play
the share is at most 0.806, a one-sided 97.5 % limit. The bound constrains ηW    , the calling
propensity averaged over the true-foul plays of the scope, not the propensity eW (z) at each
calling score.
    What it needs, and what it does not. If every missed foul in the review scope is listed (A1),
the share of true fouls that were called is 0.777 [0.744, 0.806], and the listed 0.76 [0.64, 0.90]


                                                       7
missed calls per game are all the missed true fouls; if listing is incomplete, the share is lower
and the missed fouls more numerous: over a completeness of 0.6–1, 0.68–0.78 and 0.76–1.27
per game (supplement, Table S43). In general, if a fraction κ of the uncalled true fouls is
listed, the share called is CC/(CC + INC/κ): 0.736, 0.676, 0.582 and 0.511 at completeness
0.8, 0.6, 0.4 and 0.3 (supplement, Section S10.1). Since completeness cannot exceed 1, unlisted
missed fouls can only enlarge the denominator, so 0.777 is an upper bound under any listing.
It needs only that every call inside the scope is listed, as the programme states and the data
confirm: every called review-scope segment without any linked record corresponds to a listed
play (supplement, Section S10.1), and, checked from the play-by-play side, every one of the
1,021 non-technical fouls in the review scope of the 223 games appears in the reports (1,017 as
a call of the same player; 2 as unassessed rows; 2 attributed to another player at the same
clock); and that take fouls are removed as implemented (A4, Section 4.1); it needs no tracking,
linkage, model or complete listing. It is the upper general bound for sensitivity of Kosinski and
Barnhart (2003b) when every positive test is verified, whose test ignorance region then reduces
to a curve indexed by our completeness κ, and a worst-case bound in the sense of Manski
(2003), not a new result. Counting the 3 unassessed called plays as correct calls leaves 0.777
[0.745, 0.807]; even if all 34 unassessed plays had been correct calls, the share would be 0.786.
    No lower bound of practical use. With every uncalled review-scope segment a true foul, the
formal lower bound is 0.024 [0.022, 0.026] on the augmented segments (Table 2; supplement,
Table S45). Under the proportional-selection scenario of Section 5.5 the share runs from 0.14
to 0.58, depending on the unidentified scale of completeness (supplement, Table S31). Uncalled
true fouls per game are bounded only from below, by the 0.76 [0.64, 0.90] listed missed calls
per game.
    Other ways of counting. Over detected segments, a model on the linked segments gives
0.784 [0.745, 0.820] (Section 4.2), and the registered segment model 0.791 [0.749, 0.825], kept
as the registered record. Both need a model and are computed on detected segments, not on
the listed plays, and both lie above 0.777: the linked-segment level for reasons of population,
the registered 0.791 also because missed calls are retained less often than correct calls among
the analysed records (Section 4.2; supplement, Section S10.1). The play-level 0.777 needs
neither linkage nor a model and is the level this paper reports. Variants by population, label
and weights are in the supplement (Section S10.1).


4    What completeness identifies
The idea in one paragraph. Every call inside the review scope is listed. If every uncalled
true foul is listed as well (completeness), the listed true fouls are all the true fouls, and the
share called and its variation with the pre-whistle geometry follow without the listed correct
non-calls, whose selection is the unrecorded part of the review. The rest of this section says
what is lost when completeness fails.




                                               8
4.1   Assumptions, and how each conclusion uses them
The registered plan states five assumptions, each with a parameter or a check.
• A1, completeness. Every uncalled true foul inside W is listed as an incorrect non-call:
   κ(x) = P (V = 1 | D = 0, YL = 1, x, W ) = 1; registered grid {0.6, . . . , 1}.
• A2, no false calls. f = 0; registered grid {0, 0.01, . . . , 0.05}. A2 is not needed: since every
   call is listed, A1 identifies the false-call rate, about 0.002 per non-foul segment (Section 4.2).
• A3, transport. The propensity inside W equals that outside it; δ on the logit scale,
   {−0.5, 0, 0.5}. The main results are stated for W only.
• A4, take fouls removed. Three rules apply: report rows typed as take fouls by the report
   text are removed from the play counts (Table 1); segments whose play-by-play foul carries
   the take-foul tag are removed from every segment population; and the 12 analysed records
   linked to such a segment are set aside. The tag does not cover every end-game fouling
   situation: inside the review scope, 117 called segments that the reports type as take fouls
   carry no such tag (supplement, Section S10.1).
• A5, detection and linkage do not depend on the assessment given x. Retention
   without conditioning on x does differ by assessment (Section 4.2), so we report weighted
   sensitivity analyses and state the condition on relative retention each conclusion needs.
   We treat A1 as a baseline, not a belief: under it the propensity, the prevalence and the
false-call rate are identified, and we measure every departure from it. It may fail because the
materiality criterion applies to non-calls whether or not an infraction occurred (Section 2.1): a
missed foul judged immaterial is not listed. Since listing depends on how material and how
noticeable a non-call is, completeness may vary with the play, κ(x), in a form the league’s
materials do not fix; it may also differ by foul type (Section 5.6) and within the season
(Section 6). If only a fraction κ(x) of missed fouls is listed, the regression of D on x among
CC and INC estimates

                                               e(x)
                            ẽ(x) =                         ≥ e(x),
                                      e(x) + κ(x) 1 − e(x)
   so incompleteness inflates the estimated propensity. We do not resolve whether A1 holds;
we state, for each kind of conclusion, the weakest premise about the listing it needs.
• Levels. The play-level count is an upper bound under any listing (Section 3). The model-
   based levels also need the single-index propensity of Section 4.3 with completeness constant
   or log-linear in the score, A5, and true fouls that appear as proximity segments. The level
   on linked segments is weighted for retention within the detected frame (Section 4.2); the
   registered 0.791 is unweighted, and the other variants are in the supplement (Section S10.1).
• The direction of the slope needs only A5 and a completeness that does not fall with the
   calling score: a missed foul that looks like a usually called contact must not be harder
   to list. Since logit ẽ(z) = logit e(z) − log κ(z), a constant κ shifts the level only, and a κ
   rising with the score lowers (and can reverse) the observed slope; the observed slope is then
   a lower bound on the true one, exactly so under the linear-logit forms of Section 4.3. A
   completeness that differs by foul type, where types differ in score, is one way it can fall
   with the score, and the log-linear form of Section 4.3 does not cover it.

                                                 9
• Differences between groups need no A1, only the ratio of completeness between the groups
   and equal relative retention of correct and missed calls in them; the score-adjusted ratios
   also need a completeness gradient in the score that is common to the groups or log-linear
  (supplement, Section S1.3).
   Under proportional selection (Sections 4.7, 5.5) the propensity is not point identified and
the constant-completeness grid and the envelopes do not apply; the count bound of 0.777 still
holds, and a positive observed slope is still a lower bound as long as completeness does not fall
with the score.

4.2   What completeness identifies, and what the data add
Every call inside W is listed, P (V = 1 | D = 1, W ) = 1, and under A1 every uncalled true foul
is too. The union of CC and INC is then all the true fouls in W , and


                               e(x) = P (D = 1 | YL = 1, x, W )

   is estimated by regressing D on x in the CC and INC rows. No correct non-call enters,
so the selection function q(x) = P (V = 1 | D = 0, YL = 0, x, W ) affects only the composition
of the CNC set and cannot bias e(x). Since an unlisted non-call then has YL = 0, every
segment in W is classified, and the prevalence and the false-call rate are identified as well.
With p(x) = e(x) π(x) + f (x) (1 − π(x)),

                                              p(x) − f (x)
                                     π(x) =                ,
                                              e(x) − f (x)
   with p recalibrated on the review-scope units, and π(x) = p(x)/e(x) at f = 0.
   False calls. Because every call is listed and true fouls are a few per cent of the segments,
the false-call rate hardly moves with κ: the 47 incorrect calls (7.4 % of the 638 calls) give
0.0020–0.0021 per non-foul segment for κ ≥ 0.1. The registered grid of f , 0.01–0.05, is
incompatible with the 47 incorrect calls for any completeness of at least 0.01 (a post-hoc
observation). Over the same range of completeness, the share called on the population of
the count bound is 0.68–0.78 and the missed true fouls per game 0.76–1.27 (Section 3). The
registered computation on the 24,522 bounds units, which include the 120 called segments
listed as take or other fouls, gives other values (Appendix A); segment-level per-game figures,
such as Table 4’s 0.61 under complete listing, count only the true fouls captured as segments
in the 222 detected games, and so lie below the 0.76 listed per game. The registered envelope
is archived in Appendix A (supplement, Table S47). Among the calls, incorrect calls are not
negligible, and their share along the score is the check on f = 0 for the prevalence gradient
(supplement, Section S8.4 and Table S34). Because some called segments carry no record and
some listed plays link to no segment, the segment-level quantities also rest on the linkage rule
and an assumption about unlinked plays (supplement, Section S10.1); the play-level count
does not.
   The level on linked segments. On the 24,393 review-scope segments matched to the report
plays (all review-scope segments except those linked to the 120 plays the reports list as take or


                                               10
other fouls), with the play-by-play call label and the propensity weighted for retention within
this detected frame (the pilot draw, unusable windows and failed links inside the frame count
as losses, plays outside the frame do not), the model gives 0.784 [0.745, 0.820] of true fouls
called (the interval holds the retention weights fixed; re-estimating them changes it by less
than 0.005) and 0.63 [0.50, 0.77] missed per game, the latter among the detected segments of
222 games (supplement, Table S45). It lies above 0.777 because it is computed on the plays
the detector captured in the frame, which leave out more of the listed missed calls (42 of 170
lie outside the detected frame) than of the correct calls (124 of 591); the supplement reconciles
the two step by step (Table S45, Panel D). Weights taken over all report rows give 0.779 [0.739,
0.815] instead; they correct the propensity with losses from outside the frame, and so hold only
if the out-of-frame plays can be transported into the frame (supplement, Sections S8.4 and
S10.1). The registered 0.791 is the same computation on the 24,522 segments of the bounds
analysis (the 24,513 review-scope segments and 9 linked segments just outside by their own
clock), unweighted, and is kept as the registered record. Both segment populations differ from
the population of listed plays behind the count bound 0.777, which needs neither linkage nor
a model and is the level we report.
   Retention. Comparing the report rows with the analysed records of Table 1, the intersection
games retain 0.753 of correct calls, 0.787 of incorrect calls, 0.641 of missed calls and 0.746
of correct non-calls; missed calls are retained less often because of the pilot draw and lower
linkage. Weighting by assessment corrects the overall difference but not the slope: with
retention rCC (z) and rINC (z) along the score,

                                                                     rCC (z)
                      logit eobs (z) = logit e(z) − log κ(z) + log            ,
                                                                     rINC (z)
   so the slope’s direction also needs a retention ratio that does not rise with the score (a
falling ratio only understates the slope), and a group difference needs equal relative retention.
Only usability can be checked against the score, and it is uninformative for missed calls, since
a linkage failure has no score (supplement, Section S10.2).
   Linkage. A listed play enters the segment analyses only if it links to a detected segment,
so “listed” in the segment models means Ṽ = V L. It describes the league’s listing only if the
ratio of the linkage probabilities of missed calls and correct non-calls is constant in the score.
Constant linkage of correct and missed calls adds only an intercept to the logit propensity
(slope unchanged), and the ratio for missed calls and correct non-calls rescales c (Section 5.5).
The intercept does not rescale π(z) = p(z)/e(z) uniformly, so the prevalence has no general
guarantee. In these data the league readings agree with the joint ones (supplement, Table
S32); a ratio that varies with the score would need an assumption of its own. Unlinked rows
are classified in Section S10.2; Section 6 reports what the data say about the condition.

4.3   Bounds and tipping points: the specification
We do not estimate completeness or transport; the registered plan fixes the following (units,
recalibration and bootstrap in the supplement, Section S7.1). The propensity is a function of
the calling score alone, fitted on the listed true fouls with INC weighted by 1/κ:


                                               11
                                                                PW (D | z) − f
          z = logit p̂(x),    logit e(z) = a + bz,     π(z) =                  ∈ [0, 1],
                                                                  e(z) − f
   with PW the recalibration of p̂ on the review-scope units. A uniform under-listing changes
every group’s CC-to-INC odds by the same factor, so it cannot reverse a difference between
groups. Only completeness that differs between a configuration and the rest can, and the
difference vanishes at


        κin    CCout /INCout
 ρ∗ =        =               ,        ρ∗adj = exp(−θ) for θ in logit e = a + bz + θ 1{inside},
        κout    CCin /INCin

   the registered raw form and the score-adjusted form. We read each against the range a
completeness grid can produce: 0.60–1.67 under the registered grid and 0.30–3.33 with the grid
extended to κ = 0.3. These ranges are reporting devices, not estimates; Section 5.4 sets them
against the within-season evidence. For the slope b the relevant departure is κ(z) ∝ exp(γz):
the complete-data slope is then b + γ at any scale and the cancelling gradient is γ ∗ = −b, exact
for the population logistic model with these linear-logit forms. Both linear-logit fits agree
well with the observed shares overall, with a local departure that the direct counts show too
(supplement, Section S10.3). Scale-dependent quantities need κ(z) = min{1, κ0 exp[γ(z − z0 )]}
(Section S8.5). We report levels as counts, as model-based values at (f, κ) = (0, 1) with a
game-clustered interval, and as envelopes over the grids, in the sense of partial identification
(Manski, 2003).

4.4   Comparisons built from the reports
Any study that uses the reports’ assessments to compare groups (home and away, seasons,
foul types) inherits the unrecorded materiality judgement whenever a listed correct non-call
enters its numerator or denominator. A comparison built from calls alone or from true
fouls alone is free of the selection of non-fouls (supplement, Table S4) and depends on
completeness only through its ratio between the groups. With ug the share of true fouls among
a group’s uncalled contacts in W and qg the probability that its correct non-call is listed,
INCg /CNCg = (κg /qg ) ug /(1 − ug ): a comparison of these odds needs the same κg /qg in each
group, and reading the share as a miss rate needs κg = qg . Tu (2026) estimates, by category of
play, the share of listed non-calls that were missed calls; compared across categories, that share
needs the same κg /qg in each, which the reports do not record. This concerns the assumptions
such comparisons need, not any study’s conclusions.

4.5   The main test, and what it answers
The registered plan first asked whether the pre-whistle calling score separates the listed
non-calls that were missed fouls from those that were correct: the AUC (area under the ROC
curve) of p̂(x) for INC against CNC among the analysed records. Two hypotheses must be
kept apart. (a) Among the listed plays, missed fouls and correct non-calls cannot be told
apart on the score; then the AUC is one half with no further condition. (b) The score carries

                                               12
no information about fouling among all segments. Under selective listing (b) does not imply
an AUC of one half, for two reasons: (i) if the reviewers list non-fouls that look like calls
and every missed foul, the listed correct non-calls look more like calls than the listed missed
fouls; (ii) under any listing, the test compares non-calls only, and when the propensity rises
with the score the uncalled true fouls concentrate where the score is low. The registered rule
concerns (a): informative if the 95 % interval lies above 0.65 or below 0.35, insufficient if it
lies inside (0.35, 0.65), inconclusive otherwise. A value near one half says the score shows
no strong directional separation among the listed plays; it cannot answer (b). A test of (b)
needs benchmarks in which e and q are fixed in advance, estimated on independent units, or
estimated jointly under an inference that refits every step; under completeness it reduces to a
test of the prevalence gradient, which the data identify directly (Section 5.5). Every statistic
that uses the correct non-calls (the main test, SA1, SA3, SA4, and the review budget, which
asks whether the score flags the assessments that were errors) is conditional on listing.

4.6   Grading error: the league’s assessment and the rule
Every estimand above is defined with YL . Whether the assessments are right by the rule,
Y ∗ , has three parts the data do not identify. A listed missed call may not be a foul by the
rule, which understates the share called with respect to Y ∗ . A call graded correct may be a
false call by the rule, since overturning a call needs clear and conclusive evidence; we carry
this as an under-listing factor m ∈ {1, 1.5, 2} for incorrect calls, a judgement introduced after
registration, which lowers the share called by about 0.01–0.02 and leaves the missed fouls per
game essentially unchanged (within 0.001) (supplement, Table S49). A foul by the rule on
inconclusive video is graded a correct non-call; this gap between YL and Y ∗ is not a failure of
completeness and may put the share called with respect to Y ∗ below the bound of Section 3
by an amount the data do not bound (Table S46, Panel B; Section S1.5). None of the three
touches our conclusions about the league’s assessments.

4.7   Checks by simulation
Two simulations check the argument (supplement, Section S5). In the first, with known
truth and the review structure of Section 2.4, treating non-calls as non-fouls understates
the prevalence of fouls by 0.07 to 0.10 in every setting, while given completeness the review-
propensity estimator is unaffected by the selection of non-fouls; the bounds contain the true
value for 96–99 % of units (a share of units, not a confidence coverage) but are wide, so
tipping points are the primary sensitivity summary. The second, exploratory and calibrated to
the review scope as in Brill et al. (2026), shows that one half is not a universal value for an
uninformative score: it is 0.17 with complete listing of missed fouls and non-fouls selected by
materiality. Under proportional selection, at the base slope the estimated slope changes sign
(−0.417 against 0.39) and the share called is 0.977 against a truth of 0.843; when completeness
rises with the score, the slope is biased toward zero by 0.107.




                                               13
5     The conditional analysis on the tracking data
5.1    Segments and the calling score
A foul involves two players, so the unit of analysis is a proximity segment of an offence–defence
pair: on running-clock frames with ten players on the court, a maximal run of consecutive
frames with the pair’s centroid distance at most 4.0 ft, containing at least two frames at 3.0
ft or less. Most segments are ordinary physical traffic, not contact in the rulebook’s sense.
A segment is called (D = 1) if a play-by-play contact foul by or on the pair falls within 2.5
s before its start to 0.5 s after its end (supplement, Section S3.1). Over the 631 games the
detector yields 1,052,162 segments and recovers 86.8 % of called fouls; 657 lie at take fouls,
and 21,358 of the remaining 1,051,505 (about 2 %) are called. Every feature is computed on
the second before the earlier of the closest approach and the estimated whistle onset, and a
code-base test fails if any feature reads a later frame. The features describe geometry (pair,
defender, ball, screener) and context (game and shot clock, score margin, team-foul state,
home court); the rule predicates (legal guarding position, restricted area, upward motion, and
an off-path proxy for a legal screen) are proxies computed on the same frames (supplement,
Sections S3.3–S3.4 and Table S8).
    We estimate the calling probability p(x) = P (D = 1 | x) by L2 -regularised logistic regression
with the play-by-play calls as labels, pooling foul types by necessity, since uncalled segments
have none. Predictions are cross-fitted by game in five folds, so every calling probability is
out of fold; the later fits on the review scope (PW , e, the listing model) are in sample. The
calling score z = logit p̂(x) is the single index of Section 4.3; no league assessment enters it.
A gradient-boosting model with the same features is the score of SA5. Geometry carries
essentially all the discrimination (Table 3). The full model separates called from uncalled
segments at 0.793 inside the review scope and at 0.622 among contested on-ball drives, so
most of the headline 0.841 separates contact situations from incidental proximity. The model
describes where officials call, not where fouls occur (supplement, Section S6).

5.2    Sample and inference
The registered sample is the 1,692 analysed records of Section 2.3: 445 CC, 37 IC, 1,101
CNC and 109 INC. The registered secondary analyses are SA1, the main test on shooting
fouls and screens; SA2, CC against INC among listed true fouls; SA3, the score against the
share of listed plays that should have been called; SA4, the enrichment of INC in three risk
configurations (Section 5.6); and SA5, the main test with the gradient-boosting score. Four
negative controls N1–N4, contrasts for which the plan registered an expected ordering or no
separation (supplement, Table S23), and a home-court example complete the plan. Intervals
are game-cluster bootstrap intervals that refit the review-scope recalibration PW (D | z) and
the propensity e(z) in each resample, with the calling score held fixed. Refitting the first-stage
model too (B = 200) leaves the intervals of the slope and the cancelling ratio essentially
unchanged (standard-deviation ratio 0.97–0.99); the main test’s AUC and the configuration
contrasts are conditional on the first-stage score.


                                                14
             Table 3: Out-of-sample discrimination of called from uncalled proximity
             segments (ROC-AUC), by model, feature set and population. Registered were
             the specifications of the main logistic model and of the gradient-boosting model.
             Before registration, the out-of-fold discrimination of the calling model on play-
             by-play labels was known and disclosed in the registration: 0.841 on all segments
             and 0.793 inside the review scope (gradient boosting 0.866 and 0.854); it had
             never been evaluated against an assessment. The AUC values are descriptive;
             the geometry-only and context-only rows and the contested-drive column are
             exploratory. Labels are play-by-play calls. Contested on-ball drives: segments
             in which the offensive player has the ball and moves toward the basket at more
             than 5 ft/s while the defender is within 8 ft of the basket. Review-scope call
             share: 2.6 % (628 segments) by the play-by-play label, 2.5 % (617) with the
             report-record label of the level computations.

      Model, feature set              All segments        Review scope        Contested on-ball
                                      (1,051,505; 2.0 %   (24,513; 2.6 %      drives (22,022;
                                      called)             called)             15.3 % called)
      Logistic regression (main),     0.841               0.793               0.622
      full
      Logistic regression, geometry   0.841               0.794               0.619
      only
      Logistic regression, context    0.543               0.530               0.491
      only
      Gradient boosting (SA5          0.866               0.854               0.674
      score), full


5.3     The main test
Plan. Pooling all contact fouls, we compute the AUC of the calling probability for INC (positive
class) against CNC, with a 95 % percentile interval from 2,000 game-level bootstrap replications,
and apply the three-zone rule of Section 4.5 with no registered directional expectation. The
registered power calculation (Hanley and McNeil, 1982) gave the “informative” verdict a
probability of about 0.41 at a true AUC of 0.70 and about 0.95 at 0.75.
   Result. The AUC is 0.469 [0.415, 0.526] on 109 INC and 1,101 CNC records in 216 games,
inside (0.35, 0.65), the zone the registered rule labels insufficient. The calling score shows no
strong directional separation of the listed missed fouls from the listed correct non-calls. The
statement concerns ranking among the listed plays by two calling scores trained to predict
calls (Section 4.5), and does not exclude information that is not monotone in the score. SA5
gives 0.471 [0.411, 0.534], and the thirteen registered sensitivity variants with an interval stay
in the insufficient zone, between 0.443 and 0.484. Of the other registered AUC-type analyses
only SA2 and N1 (SA2’s contrast within two small strata) leave the neighbourhood of one
half: among the listed true fouls the score separates the called from the missed at 0.640 [0.580,
0.699], so the propensity is not flat in the score (Section 5.4).

5.4     The calling propensity: slope and direction
A true foul that looks, to the on-floor model, like a usually called contact is itself more likely to
have been called, under the conditions of Section 4.1. We run the specification of Section 4.3
on 24,522 segments of 222 games (the 24,513 review-scope segments plus nine segments linked


                                                    15
to a confirmatory record just outside the scope by their own clock); 1,660 are listed and 540
are listed true fouls. The slope of logit e in z is 0.390 [0.220, 0.577] (registered computation,
500 resamples; [0.234, 0.561] with 2,000). Part of it lies between foul types: screens are
concentrated among the lowest calling scores and called less often. The pooled slope with
foul-type controls added, or on the subsets without screens, is 0.22–0.34 (0.26 [0.05, 0.47] with
play-type effects), positive, with an interval that excludes 0 except among the non-screen fouls
by both definitions (0.22 [−0.01, 0.45]). Estimated separately within each type, the evidence
is uneven: 0.45 [0.10, 0.77] within shooting fouls and 0.891 [0.193, 2.086] within screens, but
0.060 [−0.301, 0.387] within other personal fouls and 0.213 [−0.302, 0.756] within loose balls
(supplement, Section S10.5; exploratory). The direction holds for the pooled slope, with a
screen indicator, with play-type effects and without the report’s screen plays; without the
plays that either definition counts as screens the slope stays positive (0.22) but its interval
reaches 0 ([−0.01, 0.45]); without the candidate screens alone the interval is [0.00, 0.45]. Two
further checks are exploratory (supplement, Table S65). If screens by the segment’s candidate
flag are listed r times as completely as other fouls, the interval of the pooled slope reaches 0
only at r ≈ 5.7, that of the slope with play-type effects at r ≈ 1.4 (0.11 [−0.10, 0.32] at 2.73,
R2’s adjusted ratio in Section 5.6); by the report’s play type neither reaches 0 up to r = 6.
Without the lowest eighth of the score the pooled slope is 0.27 [0.06, 0.50] and the slope with
play-type effects 0.08 [−0.19, 0.37]; leaving out any other eighth changes the pooled slope
little (0.38–0.43); with play-type effects the interval reaches 0 without eighth 3 ([−0.01, 0.45]).
Against each departure taken alone the pooled slope holds up to a screen ratio of about 5.7
or a completeness factor of 2.25; acting together they bring its interval to 0 sooner: if screen
candidates are listed more than about 1.65 times as completely as other fouls, a gradient
inside the registered range (a factor of at most 1.67) suffices, and at the screen contrast’s
ratio of 2.73 a factor of 1.32; the point estimate stays positive throughout the registered range
(supplement, Table S65). Within types the direction is suggested, not established. The factors
below, 3.88 and 2.25, belong to the pooled registered model without type controls and do
not carry over to the type-controlled slopes. With the foul type held fixed the corresponding
factors are smaller (cancelling factor 2.5, interval reaching 0 at 1.2 with play-type effects), the
latter inside the registered grid’s range of 0.60–1.67. Under the linkage and retention weights,
the end-game filters, month fixed effects, one call label and the registered sensitivity variants
the slope lies between 0.345 and 0.463 (record-level re-estimates for the registered variants,
segment-level fits otherwise), every interval excluding 0; the exception is the small subsample
of 21 correct calls with an exactly observed whistle onset, 0.165 [−0.160, 0.550] (supplement,
Tables S27 and S64; Sections S10.1, S10.2, S10.5 and S14.2). Figure 2 shows the called share
and the fitted propensity by eighth of the score, with the share of screens in each eighth. Over
geometry, the propensity is below 0.6 for loose contact far from the basket and above 0.8 for
tight contact near it, the same gradient as the floor’s call rate, and partly a composition effect
of foul types (supplement, Figure S11 and Section S10.5). Since the score is itself a model of
calling, a positive slope is partly a validation of that model on a new label.
   The direction. The cancelling gradient is γ ∗ = −0.390 per unit of the score. Among the 540
listed true fouls z runs from −4.86 at the 10th percentile to −1.38 at the 90th, a range of 3.47.


                                                16
                        1.0


                        0.9
 CC / (CC + INC)



                        0.8
  called share




                        0.7


                        0.6


                        0.5                                                    registered linear-logit propensity, mean
                                                                               observed called share, Wilson 95 % interval
                        0.4

                                                                                          screen candidate (segment flag)
                        0.6
         screen share




                                                                                          screen (report's play type)

                        0.4

                        0.2

                        0.0
                                     1          2          3          4         5          6           7          8
                                  (−5.21)    (−4.24)    (−3.71)    (−3.19)   (−2.65)    (−2.21)     (−1.75)    (−1.20)
                                        eighth of the calling score among the listed true fouls (median score z)


                              Figure 2: The calling propensity along the calling score, and the foul types
                              behind it. The 540 listed true-foul segments of the review scope (435 called, 105
                              missed), in eighths of the out-of-fold calling score z (67 or 68 each; median z
                              in parentheses). Top: the observed called share CC/(CC + INC) with Wilson
                              95 % intervals (points), and the mean of the registered single-index propensity,
                              logit e = a + bz, in each eighth (line). Bottom (exploratory): the share of
                              screens in each eighth, by the report’s play type (from the comment text) and
                              by the screen-candidate flag of the segment. The lowest eighth, where the called
                              share is lowest, holds the largest share of the screens by either definition; part
                              of the slope is a difference between foul types (Section 5.4; supplement, Section
                              S10.5).


Under the log-linear form of Section 4.3, κ(z) ∝ exp(γz) (and likewise for relative retention),
for the slope to be an artefact completeness would have to fall by a factor of 3.88 across that
range (1.67 per standard deviation), to about 0.26 at the 90th percentile if the 10th is listed
completely. A relative retention of correct calls rising by 3.88 would do the same (Section 4.2).
The two multiply: the slope depends on them only through the difference of their log-slopes,
so any combination with product 3.88 cancels it (completeness halving with relative retention
rising by 1.94, or the registered grid’s largest ratio, 1.67, with retention rising by 2.32). With
sampling error, the 95 % interval reaches 0 at a combined factor of 2.25 (supplement, Figure
S10): 3.88 cancels the point estimate, 2.25, from the lower end of the 2,000-resample interval,
removes its significance. On the partially role-corrected data (Section 7.1), with its own score
span (3.349), the factors are 3.61 and 1.98 (the latter from the 2,000-resample interval [0.203,
0.575]; supplement, Table S57); with completeness falling by 1.67, a rise in relative retention
of 1.18 would then bring the interval to 0. Only the retention of correct calls can be checked;
it falls slightly with the score (slope of being analysed on the score −0.33 [−0.70, 0.04]), the


                                                                     17
direction that understates the slope. Refitting slope and range in each of 1,000 game-cluster
resamples gives a cancelling ratio of 3.88 [2.22, 7.45] (exploratory); 0.4 % of resamples lie
within the reach of the registered grid (at most 1.67) and 30 % within that of the grid extended
to 0.3 (at most 3.33); with a 3-df spline the ratio is 3.56 (Section S10.3). Given its sampling
error, the sign of the pooled slope survives any log-linear completeness gradient the registered
grid allows, taken alone, but not every one the extended grid allows; a completeness that
differs by foul type is not of this form (Section 4.1), and combined with a screen ratio above
about 1.65 a gradient inside the registered range already brings the interval to 0 (supplement,
Table S65). These ranges are reporting devices, not estimates. A uniformly low completeness
leaves the slope unchanged; only its fall across the score matters. If completeness is assumed
to be at least some floor at every score, the fall is capped at 1/floor: 1.67 at the registered floor
of 0.6, and 2.27 at a pointwise floor of 0.44, just beyond the 2.25 at which the slope’s 95 %
interval reaches 0; the point estimate keeps its sign down to a pointwise floor of about 0.26
(factor 3.88). The pointwise floor is a sensitivity scenario, not an estimate: the within-season
comparison (Section 6) suggests that overall completeness may be low, but an overall level
near 0.44 does not bound completeness at every score.

5.5   What the data say about information, by listing mechanism
Whether the score carries information about fouling among all segments, hypothesis (b) of
Section 4.5, depends on how missed fouls are listed (exploratory). If every missed foul is
listed, the prevalence is identified. On the segment population matched to the play set (24,393
segments, false calls set to zero), π(z) = PW (D | z)/e(z) is about an order of magnitude higher
at the 90th percentile of the score than at the 10th: 12.06 [9.79, 14.85] (2,000 resamples) under
the linear logit, 19.7 [12.6, 35.4] under 3-df splines (Section S10.3), and 11.27 [9.39, 13.34] with
every linked record of any retention status counted as listed, the label of Table 4. Counted
directly by quintile of the score, the prevalence rises from 0.004 to 0.077 (supplement, Section
S10.3). The calling probability rises at 0.91 per unit of the score and the propensity at 0.39,
so under complete listing the gradient is mostly in the prevalence.
   Under proportional selection, missed fouls are listed with probabilities proportional to
those of non-fouls at the same score: κ(z) = c qnf (z), with qnf the listing probability of uncalled
non-fouls. The league’s description of the listing motivates the scenario but does not imply it;
the data give the joint listing and linkage of the label, proportionality is an added assumption,
and the scale c is not identified. Solved to reproduce the observed listing of uncalled segments,
the model implies the same numbers of listed missed calls and correct non-calls at every c
(Section S8.4), and the scale decides the gradient. The slope of the propensity, by contrast, is
identified under the scenario: about 1.0 (1.03 [0.89, 1.18]) at every scale up to the cap, and
only the level depends on the unidentified scale (supplement, Table S33). We detect no clear
difference in prevalence between the two percentiles up to c̃ = 1/ max q = 2.15, just below the
joint cap onset c̃0 = 2.27 at which the listing of misses first reaches 1 on some segment (ratio
1.14 there): 0.86 [0.59, 1.24] at c̃ = 1, 1.08 [0.74, 1.54] at 2 and 1.11 [0.78, 1.61] at 2.15 (100
game-cluster resamples; the league reading of Table S32 gives close values with 2,000). At



                                                 18
c̃ = 1 the scenario implies about 14 uncalled true fouls per game in the review scope, against
2.3 called; the share called reaches about 0.4 only by c̃ = 5. Across the seven months of
reports, misses per correct call and correct non-calls per game rise together (Spearman 0.71, p
= 0.07), as proportional selection would predict, but so would a changing grading standard or
a changing listing of both kinds; the comparison does not test the scenario. Scales at which
the listing of misses saturates at 1 for call-like contacts give a clearer positive difference (Table
S31). The implied INC-versus-CNC AUC, 0.440 [0.377, 0.500] under every mechanism and
scale (100 resamples; its interval reaching 0.5) (observed 0.467 on the segments of this label;
0.469 on the analysed records), says nothing the counts do not. Under every mechanism the
fit implies 136.3 listed missed calls against 119 observed (+15 %) and 1,080.1 correct non-calls
against 1,097 (supplement, Section S8.4). A single label rule for segments with several records,
and the league’s own listing with in-frame linkage constant along the score, give close values:
11.24 [9.23, 13.67] and 0.781 under complete listing, 0.88–1.14 under proportional selection
up to its cap onset c0 = 2.18 (Section S8.4 and Table S32). With every call listed, the data
identify π(z) e(z); how it splits depends on a completeness scale the reports do not record
(Section S8.5).

            Table 4: Listed uncalled review-scope segments implied by the fitted models
            (exploratory), by listing of missed fouls: implied INC / CNC, prevalence ratio (π
            at the 90th over the 10th percentile of the score), share of true fouls called and
            implied INC-vs-CNC AUC. Population: the detected frame, the 24,393 segments
            of the population matched to the play set (508 called). Label: every uncalled
            segment linked to a listed non-call of any retention status (119 INC, 1,097
            CNC; a segment with several records takes its first), listing and linkage jointly
            (Section 4.2). Parameters: complete joint listing (κ lINC = 1), or proportional
            selection at the joint scale c̃ = c lINC /lCNC , which is not identified; without
            weights, false calls set to zero. Last row, a sensitivity: the 5 INC and 46
            CNC in-frame candidates (on 5 and 45 distinct segments) added to the label
            (proportional selection at c̃ = 1, 2, 1/ max q: 0.87, 1.10, 1.15; dashes: not
            computed). The share called under complete listing (0.789) is the selection
            model’s fit on this label, unweighted; the level on linked segments, and why
            segment levels lie above the play count, are in Section 4.2. Solver and linkage:
            Section S8.4; capped scales: Table S31; league reading: Table S32; unlinked
            rows: Section S10.2.

   Listing of missed fouls          Implied        Prevalence      Share of     Uncalled     Implied
                                    listed INC /   ratio, 90th /   true fouls   true fouls   INC-vs-
                                    CNC            10th            called       per game     CNC AUC
                                                   percentile      (model-
                                                                   implied)
   Complete joint listing           136.3 /        11.27           0.789        0.61         0.440
                                    1,080.1
   Proportional selection, c̃ = 1   136.3 /        0.86            0.140        14.1         0.440
                                    1,080.1
   Proportional selection, c̃ = 2   136.3 /        1.08            0.232        7.6          0.440
                                    1,080.1
   Proportional selection,          136.3 /        1.11            0.244        7.1          0.440
   c̃ = 1/ max q (2.15)             1,080.1
   Sensitivity: label with the      —              10.80           —            —            0.441
   in-frame candidates (124 /
   1,142 listed); complete joint
   listing



                                                     19
5.6   Configuration contrasts and their tipping points
Among the listed true fouls, screen fouls were called less often than others. The reports
cannot separate this from a completeness that differs by foul type within the extended grid, a
grading standard that differs by type, or which official decides, so we state it as a description.
The three registered configurations, built from the rule predicates, are R1, a drive against a
defender without legal guarding position and outside the restricted area; R2, screen contact
with the screener moving off the defender’s path; and R3, the ball close to the offensive player
and rising, with no legal guarding position. Figure 3 and Table 5 give, for each, the share
of listed true fouls called inside and outside it and the registered and score-adjusted tipping
ratios of Section 4.3. R1 and R3 rest on 5 and 11 missed fouls inside. R2’s difference is the
most stable: its interval excludes 1 under every interval method and after score adjustment
(2.73 [1.52, 5.08] adjusted); with end-game fouling situations set aside, the adjusted R2 ratio
falls to 2.10; the lower end of its 95 % interval lies at about 1 (0.94–1.02 across eight runs
of 2,000 resamples; 1.05 by profile likelihood), so in that subpopulation the difference is not
clearly separated from none (Section S10.5). R1’s excludes 1 narrowly after adjustment (0.41
[0.14, 0.97], profile likelihood) and R3’s does not (0.89 [0.41, 1.77], profile likelihood; the
bootstrap intervals are in Table 5); by profile likelihood, a method not registered for it, even
R3’s registered interval reaches 1 (0.54 [0.26, 1.01], against [0.25, 0.86] from the registered 300
resamples and [0.25, 0.93] from 2,000; supplement, Table S24). The intervals of the three ratios
are not adjusted for multiplicity. Inside R1 and R3 true fouls were called more often than
outside; for R2 the difference is reversed and the largest. At equal score, missed fouls on such
screens would have to be listed 2.73 times as completely as other missed fouls to remove R2’s
point difference: outside the registered range 0.60–1.67, inside the extended range 0.30–3.33.
A relative completeness inside the registered range suffices to remove its significance, since the
lower end, 1.52, lies below 1.67. On the partially role-corrected data (Section 7.1) the adjusted
ratio is 2.41 [1.29, 4.52], with the same reading; three missed screen fouls leave R2, and its
registered ratio falls from 3.87 to 3.34 [1.89, 6.11]. The tipping ratios also need equal relative
retention (Section 4.2), which screens do not have; for screens defined by the reports’ text,
retention understates the contrast rather than producing it (Section S10.2).

5.7   Other registered analyses
The other registered analyses are in the supplement. SA2 and SA5 are reported in Section 5.3
and SA4 in Table 5; SA1 and SA3 are consistent with the main test (Table S23; SA3:
supplement, Section S7.2 and Figure S5). Of the negative controls, N2 and N4 behaved as
registered; N1 was non-informative, and N3, registered to fall clearly below the main test, did
not (0.518 [0.456, 0.585]), since the main test is itself near one half; so the controls cannot say
whether the main test reflects a lack of information or a failure of method (Section S7.5). In
the review budget the calling score does not say which assessments were errors (Section S7.8);
the sensitivity variants are in Section S7.9 and Table S27, the extrapolation of the levels to the
rest of the game under A3 in Section S7.7, and the home-court example, with no detectable
difference, in Section S7.4.


                                                20
           Table 5: Configuration contrasts: the registered enrichment test (SA4; INC
           against CNC, Fisher’s exact test with Holm’s correction, records treated as
           independent), the registered called shares and tipping ratios (300-resample game-
           cluster intervals), and the exploratory score-adjusted tipping ratio ρ∗ = exp(−θ)
           (95 % CI). With end-game fouling situations set aside under the follow-up’s
           filter, the adjusted ratios are 0.34 [0.00, 0.88] (resampled interval degenerate at
           0; profile likelihood [0.08, 0.99]), 2.10 [1.01, 4.28] and 0.86 [0.32, 1.95] (2,000
           resamples; for R2 the lower end is 0.94–1.02 across eight seeds; Section S10.5).
           Records for SA4 (R1: 6 INC, 84 CNC inside); listed true-foul segments for the
           shares and ratios (435 CC, 105 INC; R1: 64 / 5). A game-clustered check of
           SA4 is in Section S7.3.

 Configuration             SA4 odds       CC share        CC /      ρ∗ registered       ρ∗ score-adjusted
                           ratio (p;      inside /        INC       [95 % CI]           [95 % CI]
                           Holm)          outside         inside                        (exploratory)
 R1: drive, no legal       0.71 (0.565;   0.928 /         64 / 5    0.29 [0.08, 0.62]   0.41 [0.09, 0.94]
 guarding position,        1.000)         0.788
 outside the restricted
 area
 R2: screen contact,       1.37 (0.178;   0.574 /         39 / 29   3.87 [2.25, 6.54]   2.73 [1.52, 5.08]
 screener moving off the   0.534)         0.839
 defender’s path
 R3: ball close to the     0.80 (0.644;   0.876 /         78 / 11   0.54 [0.25, 0.86]   0.89 [0.40, 1.72]
 offensive player and      1.000)         0.792
 rising, no legal
 guarding position
 Any screen candidate —    —              —               60 / 41   —                   2.93 [1.72, 5.06]
 the data-preparation
 layer’s flag on which
 R2 is built
 (exploratory)



   The registered follow-up (Section S9; registered after the first-stage results) asked whether
segments in the last two minutes of close games are called at a different rate from segments
with an equal geometric score elsewhere, and how calls on screens relate to a centroid reading
of the screen rule. It found higher odds of a call for close-late segments (the fourth period or
overtime, at most 2:00 left, a margin of at most 5 points at the 2:00 mark) at equal geometric
score: odds ratio 1.331 [1.218, 1.454], “more calls” by the registered rule. The crude call
rates disclosed in the registration already implied an odds ratio of about 1.34, a point the
registration did not state; the registered estimate adds an interval and a geometric adjustment
rather than a new direction. With end-game fouling situations excluded by a post-hoc filter,
the exploratory analysis found no detectable difference in the remaining sample (1.008 [0.898,
1.130]), while late segments of games that are not close keep a small excess (1.110 [1.014,
1.216]). The two estimates describe different populations; the filtered one does not replace the
registered result or establish equal calling rates. Neither separates foul prevalence from the
propensity to call a true foul, so neither identifies transport (A3). On screens, offensive fouls
are called on very few candidate screens, and the call rate rises slightly with the screener’s
off-path speed (registered slope +0.051 [+0.019, +0.082] per ft/s), on a permissive centroid
proxy of the screen rule (Section S9.4).




                                                     21
              R1



              R2



              R3


                   0.05     0.1        0.2              0.5         1          2                5   10
                                        tipping ratio ρ * = κin/κout (log scale)
                                  attainable, κ ≥ 0.3          registered
                                  attainable, κ ≥ 0.6          adjusted for the calling score



           Figure 3: Tipping points of the configuration contrasts. For each registered risk
           configuration (Section 5.6, Table 5), the relative completeness ρ∗ = κin /κout that
           would cancel the observed difference in the calling propensity, on a logarithmic
           axis from 0.04 to 12, with 95 % game-cluster bootstrap intervals: registered
           ratio from the raw called shares (filled; 300 resamples as registered, 2,000 in
           Table S24) and score-adjusted ratio (hollow; exploratory; 2,000 resamples). 1
           marks no difference. Darker band: the range 0.60–1.67 attainable under the
           registered grid κ ∈ [0.6, 1]; lighter band: 0.30–3.33 with the grid extended to
           κ = 0.3 (exploratory). Descriptive contrasts among listed true fouls. With
           end-game fouling situations excluded by the follow-up’s filter, R2’s adjusted
           ratio is 2.10, with the lower end of its interval at about 1 (Section 5.6). The
           share called over the registered grids of false-call rate and completeness is in
           Figure S9.


6    Selection, linkage and retention: what each result needs
Table 6 summarises the principal empirical results, their grade and the premises each needs
(Section 4.1); the checks are in Sections 3–5. For completeness, what matters is its shape more
than its level (Sections 5.4 and 5.5); for retention, only that of correct calls can be checked
along the score (Section 4.2). Two points add to the table.
    Linkage. The label of the segment models is listing and linkage jointly (Section 4.2). Of
the listed non-calls, 45 INC and 333 CNC link to no segment, mostly because no segment of
the pair lies near the reported clock (24, 132) or the play falls in a tracking hole (12, 117);
over all listed rows the linkage rates are 0.735 for INC and 0.774 for CNC. For listed non-calls
whose pair has a segment near the reported clock they are 0.954 and 0.952, with slopes on the
score of 0.45 [−0.69, 1.41] and 0.51 [0.30, 0.76]: there the data do not contradict the condition
for reading the label as the league’s listing, though the slope for missed calls is imprecise;
outside that range linkage cannot be studied along the score (supplement, Section S10.2).
    The listing within the season. The 223 intersection games list 0.76 missed calls per game,
with a called share CC/(CC + INC) of 0.777; the season’s other 187 report games list 1.26
per game with a called share of 0.693, a gap of the calendar rather than of tracking coverage.
Listed missed calls per correct call rose after January while correct calls per game showed no
trend (supplement, Section S14.2); a more inclusive listing, a stricter grading or a change in
calling fit the rise, and the reports cannot separate them. Per correct call, the intersection


                                                          22
games list 0.597 [0.447, 0.765] times the missed calls of February to April and 0.438 [0.321,
0.625] times those of March. These ratios are relative completeness: they are the completeness
of the intersection games only if neither calling nor grading changed and the later listing was
complete (supplement, Section S10.1). Month fixed effects leave the slope and the share called
unchanged (Section S14.2). The listing of correct non-calls grew about 2.5-fold within the
analysed window, which the main test and SA1–SA4 pool.


7     Discussion and conclusion
7.1   Limitations
What two-dimensional centroids cannot see. Arms, hands, feet, torso orientation,
verticality and jump height are unobserved, and every rule predicate is a proxy (Section 5.1;
supplement, Sections S3.4 and S6.4). Positional jitter is small, so the dominant error is
structural (supplement, Section S11).
    Detection, timing and the model. The detector misses some called fouls, the whistle
onset is mostly estimated, and the main score is, by design, a readable L2 logistic regression
without player or official effects; the registered variants, SA5 with gradient boosting and the
exploratory checks give the same answers (Section 5.3; supplement, Sections S3, S4, S10.2 and
S10.5).
    Offence and defence roles. The possession ledger of the data-preparation layer can
reverse offence and defence near possession starts, and a post-hoc correction there is partial.
With every feature rebuilt on the partially corrected roles, or with the segments within 3 s of
a possession start removed, no reading changes (supplement, Section S10.2).
    Links of the listed non-calls. A listed non-call is linked to a segment by its clock
window and the players’ closest approach (Section 2.3); whether the linked segment is the
contact the report describes was not checked record by record. The segment-level results
hold for these algorithmic links: the checks of Section 6 and the supplement (Section S10.2)
show how sensitive they are to the errors examined there, not how often a link is right. The
play-level count bound does not depend on linkage.
    Review scope and season. Every statement joining the tracking to the reports concerns
the review scope of the October–January 2015-16 reports (for the calling model, all 631 tracked
games and the whole game; for months and seasons, the reports alone). Transport to the
rest of the game needs A3 (supplement, Section S7.7), which none of our analyses tests. The
analysed records come from 221 of the 223 intersection games and include 109 listed missed
calls, against the 406 contact-foul misses in the season’s reports. On the reports’ text alone,
2015-16 resembles later seasons in its calls (a raw CC/(CC + INC) of 0.73, inside the 0.66–0.87
of the later seasons up to 2024-25) but not in its listed non-calls, whose listing grew later, so no
result that conditions on the correct non-calls, including the main test, should be transported
(supplement, Section S14).




                                                23
           Table 6: The principal empirical results: grade (Section 1) and premises
           (Section 4.1). Rows describe the review scope of the October–January 2015-16
           reports, except the first (the reports alone), the close-late row (all 631 tracked
           games) and the last (the reports of October to April).

Result                                               Grade                What it needs               Where
Share of true-foul plays called, listed or not: at   Exploratory          Every call listed; take     Section 3
most 0.777 [0.744, 0.806] (0.777 [0.745, 0.807]                           fouls removed
with the 3 unassessed calls counted as correct),
exact under complete listing; missed true fouls
at least 0.76 [0.64, 0.90] per game; no lower
bound of practical use
Listed missed fouls not strongly separated           Confirmatory         The registered rule; a      Sections
from listed correct non-calls: AUC 0.469                                  statement about             4.5, 5.3
[0.415, 0.526], “insufficient”; SA5 0.471 [0.411,                         ranking among the
0.534]                                                                    listed plays
Other registered analyses: SA1, SA3, the             Registered,          As registered               Section 5.7
home-court example and the review budget             descriptive
consistent with the main test; N2 and N4 as
registered, N1 non-informative, N3 not below
the main test
The propensity rises with the calling score:         Registered,          A5; completeness not        Section 5.4
pooled slope 0.390 [0.220, 0.577]; 0.22–0.34         descriptive; type    falling with the score; a
with type controls or without screens; within        analyses             retention ratio not
types suggested, not established (uneven             exploratory          rising with it
within single types; 0.08 [−0.19, 0.37] with
play-type effects without the lowest eighth)
Factors that cancel the slope or bring its           Exploratory          The log-linear form; a      Section 5.4
interval to 0 under log-linear completeness and                           pointwise floor is a
retention: pooled 3.88 [2.22, 7.45] (1,000                                scenario, not an
resamples) and 2.25; with play-type effects                               estimate
2.47 and 1.17, and the interval reaches 0 if
screens (by the candidate flag) are listed about
1.4 times as completely as other fouls, or
without the lowest eighth of the score; screen
ratio and gradient together: interval reaches 0
from a ratio of about 1.65 within the registered
range; point estimate positive throughout
Share of true fouls called on detected               Registered record;   A1 (at κ = 1); the          Sections 3,
segments, by a model: 0.784 [0.745, 0.820]           linked segments:     single-index form; A5       4.2
(linked segments matched to the report plays,        exploratory
weighted for in-frame retention); 0.791 [0.749,
0.825] (registered record); both above 0.777,
the first for reasons of population, the second
also through the lower retention of missed calls
Prevalence ratio, 90th to 10th percentile of the     Exploratory          The listing mechanism;      Section 5.5
score: 12.1 (linear logit) and 19.7 (splines)                             only the product of
under complete listing; no clear difference                               prevalence and
under proportional selection up to the cap                                propensity is identified
onset
Configuration contrasts R1–R3: screen fouls          Registered,          The ratio of                Section 5.6
(R2) called less often; adjusted tipping ratio       descriptive; R2’s    completeness between
2.73 [1.52, 5.08], lower end about 1 without         reading              the groups; equal
end-game fouling situations                          exploratory          relative retention
Close-late call-rate contrast at equal geometric     Registered,          A comparison of calling     Section 5.7
score: OR 1.331 [1.218, 1.454], a direction the      descriptive          rates, uninformative
disclosed crude rates implied; 1.008 [0.898,         (second              about A3
1.130] without end-game fouling situations           registration);
                                                     filtered:
                                                     exploratory
Listed missed calls per correct call rose within     Exploratory          Calling and grading         Section 6
2015-16; per correct call the October–January                             unchanged, to read the
reports list 0.597 times the missed calls of                              ratio as relative
February–April                                                            completeness
                                                        24
7.2   What would change the conclusions
Four things would. The first is an independent video review of the 22,669 uncalled review-scope
segments that the reports do not list. The league lists the more noticeable non-calls and a
panel watching broadcast video also detects noticeable fouls more readily, so the two lists
are dependent through a salience that cannot be stratified away: the panel would overstate
completeness and give a tighter upper bound than 0.777, not an estimate. Broadcast footage
also shows the score, the teams and the crowd, so the panel cannot be blind to them without
edited clips (frame, sample sizes and calibration: supplement, Section S10.6). The second is
features that see limbs (pose estimates, or the richer tracking the league now collects), which
would make the rule predicates less of a proxy and let the main question be asked of segments
no reviewer selected. The third is a registered analysis of a later season with the calling model
transported, separating changes in the listing (Section 6) from changes in calling. The fourth
needs no tracking: did the listed missed calls rise within the categories newly brought in when
later reports expanded their listing of non-calls? If not, the marginal misses were already
listed; the comparison is informative only if the true miss rate and the calling standard stayed
stable, and only for the materiality layer of completeness.

7.3   Beyond the last two minutes
The structure studied here, with every decision logged, a selective review in some contexts,
and narratives written after the verdict, is not peculiar to basketball (video review in other
sports, appeals, clinical audits). The identification argument transfers with its condition: a
selective review that covers every positive decision identifies the propensity of a true positive
to be decided positively, provided it lists every missed positive. So do the reporting devices (a
one-sided bound for levels, a relative completeness for differences, a completeness gradient for
slopes) and the lesson of Section 4.5 on tests inside a sample whose negatives the reviewers
chose. So does a lesson of the design: pairing an official review with sensor data lets the
assessment leak into a feature, a usability rule or a sampling frame and create a signal that
out-of-sample evaluation confirms, and none of the eight pitfalls we met — among them a
usability rule that needed tracked frames after the contact, smoothing that reads past the
end of the window, and a review text that depends on the assessment — was visible in a
cross-validated performance number. Of every filter, anchor and segment rule one must ask
whether it could be computed had the decision gone the other way (supplement, Section S4
and Table S11).

7.4   Conclusion
Under a completeness condition it does not itself guarantee, a selective review of officiating
decisions identifies how the propensity to call a true foul varies with a calling score built from
the geometry of the contact; it does not identify the completeness of its own listing or the
propensity outside the review scope, which we report as bounds and tipping points.
   In the only season with public player tracking, to our knowledge, at most about 78 % of
all true-foul plays, listed or not, in the review scope of the 223 games of October 2015 to

                                               25
January 2016 with tracking were called; this bound uses only the report counts, and they give
no lower bound of practical use. The propensity rises with the calling score, partly between
foul types, if completeness does not fall with the score and the relative retention of correct
and missed calls does not rise with it; within types the rise is suggested, not established, since
with play-type effects its interval reaches 0 under a completeness gradient of 1.17, if screens
(by the candidate flag) are listed about 1.4 times as completely as other fouls, or without the
lowest eighth of the score. By the pre-registered criterion the calling score showed no strong
directional separation of the listed missed fouls from the listed correct non-calls; the test had
limited power to declare the score informative, but its interval excludes strong separation in
either direction (Section 5.3), and it concerns ranking among the listed plays, not the score’s
information on fouling.


References
Alonzo, T. A. and Pepe, M. S. (2005). Assessing accuracy of a continuous screening test in the presence
  of verification bias. Journal of the Royal Statistical Society: Series C (Applied Statistics), 54:173–190.
  https://doi.org/10.1111/j.1467-9876.2005.00477.x.
atlhawksfanatic (2025). L2M: Last two minute report data from the NBA. GitHub repository, https:
   //github.com/atlhawksfanatic/L2M; file 1-tidy/L2M/L2M_stats_nba.csv at commit 330ab64a. Accessed
   2026-09-25. LICENSE at that commit: MIT License, Copyright (c) 2019 atlhawksfanatic. The original reports
   are published by the NBA.
Begg, C. B. and Greenes, R. A. (1983). Assessment of diagnostic tests when disease verification is subject to
  selection bias. Biometrics, 39:207–215. https://doi.org/10.2307/2530820.
Bekker, J. and Davis, J. (2020). Learning from positive and unlabeled data: a survey. Machine Learning,
  109:719–760. https://doi.org/10.1007/s10994-020-05877-5.
Bekker, J., Robberechts, P., and Davis, J. (2019). Beyond the selected completely at random assumption for
  learning from positive and unlabeled data. In Machine Learning and Knowledge Discovery in Databases
  (ECML PKDD 2019), volume 11907 of Lecture Notes in Computer Science, pages 71–85. Springer. Part II.
  https://doi.org/10.1007/978-3-030-46147-8_5.
Belasen, A. R., Belasen, A. T., and Olbrecht, A. M. (2025). With the game on the (betting) line: NBA referee
  performance in the last two minutes. Journal of Sports Economics, 26:913–935. https://doi.org/10.1177/15
  270025251369447.
Breslow, N. E. and Cain, K. C. (1988). Logistic regression for two-stage case-control data. Biometrika, 75:11–20.
  https://doi.org/10.2307/2336429.
Brill, R. S., Yurko, R., and Wyner, A. J. (2026). Exploring the difficulty of estimating win probability: a
  simulation study. Journal of Quantitative Analysis in Sports, 22:105–115. Published online 25 September
  2025. https://doi.org/10.1515/jqas-2024-0130.
Bunker, R. P., Duy, V. N. L., Tabei, Y., Takeuchi, I., and Fujii, K. (2025). Multi-agent statistically discriminative
  sub-trajectory mining and an application to NBA basketball. Journal of Quantitative Analysis in Sports,
  21:273–292. https://doi.org/10.1515/jqas-2023-0039.
Cervone, D., D’Amour, A., Bornn, L., and Goldsberry, K. (2016). A multiresolution stochastic process model
  for predicting basketball possession outcomes. Journal of the American Statistical Association, 111:585–599.
  arXiv:1408.0777. https://doi.org/10.1080/01621459.2016.1141685.
Day, N. E. (1985). Estimating the sensitivity of a screening test. Journal of Epidemiology and Community
  Health, 39:364–366. https://doi.org/10.1136/jech.39.4.364.
Deshpande, S. K. and Wyner, A. (2017). A hierarchical Bayesian model of pitch framing. Journal of Quantitative
  Analysis in Sports, 13:95–112. https://doi.org/10.1515/jqas-2017-0027.



                                                        26
Deutscher, C. (2015). No referee bias in the NBA: New evidence with leagues’ assessment data. Journal of
  Sports Analytics, 1:91–96. https://doi.org/10.3233/JSA-150012.
Elkan, C. and Noto, K. (2008). Learning classifiers from only positive and unlabeled data. In Proceedings of the
  14th ACM SIGKDD International Conference on Knowledge Discovery and Data Mining, pages 213–220.
  https://doi.org/10.1145/1401890.1401920.
Fluss, R., Reiser, B., Faraggi, D., and Rotnitzky, A. (2009). Estimation of the ROC curve under verification
  bias. Biometrical Journal, 51:475–490. https://doi.org/10.1002/bimj.200800128.
Franks, A., Miller, A., Bornn, L., and Goldsberry, K. (2015). Characterizing the spatial structure of defensive
  skill in professional basketball. Annals of Applied Statistics, 9:94–121. https://doi.org/10.1214/14-AOAS799.
Gong, H. (2022). The effect of the crowd on home bias: Evidence from NBA games during the COVID-19
  pandemic. Journal of Sports Economics, 23:950–975. https://doi.org/10.1177/15270025211073337.
Hanley, J. A. and McNeil, B. J. (1982). The meaning and use of the area under a receiver operating characteristic
  (ROC) curve. Radiology, 143:29–36. https://doi.org/10.1148/radiology.143.1.7063747.
Held, J., Cioppa, A., Giancola, S., Hamdi, A., Ghanem, B., and Van Droogenbroeck, M. (2023). VARS: Video
  assistant referee system for automated soccer decision making from multiple views. In Proceedings of the
  IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops, pages 5086–5097.
Hendrycks, D., Mazeika, M., Wilson, D., and Gimpel, K. (2018). Using trusted data to train deep networks on
  labels corrupted by severe noise. In Advances in Neural Information Processing Systems 31. arXiv:1802.05300.
Hunter, D. J. (2018). New metrics for evaluating home plate umpire consistency and accuracy. Journal of
  Quantitative Analysis in Sports, 14:159–172. https://doi.org/10.1515/jqas-2018-0061.
Kleinberg, J., Lakkaraju, H., Leskovec, J., Ludwig, J., and Mullainathan, S. (2018). Human decisions and
  machine predictions. Quarterly Journal of Economics, 133:237–293. https://doi.org/10.1093/qje/qjx032.
Kosinski, A. S. and Barnhart, H. X. (2003a). Accounting for nonignorable verification bias in assessment of
  diagnostic tests. Biometrics, 59:163–171. https://doi.org/10.1111/1541-0420.00019.
Kosinski, A. S. and Barnhart, H. X. (2003b). A global sensitivity analysis of performance of a medical diagnostic
  test when verification bias is present. Statistics in Medicine, 22:2711–2721. https://doi.org/10.1002/sim.1517.
Lakkaraju, H., Kleinberg, J., Leskovec, J., Ludwig, J., and Mullainathan, S. (2017). The selective labels
  problem: Evaluating algorithmic predictions in the presence of unobservables. In Proceedings of the
  23rd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining, pages 275–284.
  https://doi.org/10.1145/3097983.3098066.
linouk23 (2016). NBA-Player-Movements. Data repository, GitHub, https://github.com/linouk23/NBA-Pla
   yer-Movements; directory data/2016.NBA.Raw.SportVU.Game.Logs (636 archives of the 2015-16 SportVU
   logs) at commit f7d4cf2c (19 September 2016). Accessed 2026-09-25. No licence is stated in the repository.
Liu, D. and Zhou, X.-H. (2010). A model for adjusting for nonignorable verification bias in estimation of the
  ROC curve and its area with likelihood-based approach. Biometrics, 66:1119–1128. https://doi.org/10.1111/
  j.1541-0420.2010.01397.x.
Manski, C. F. (2003). Partial Identification of Probability Distributions. Springer.
Mocan, N. and Osborne-Christenson, E. (2024). In-group favoritism and peer effects in wrongful acquittals:
 National Basketball Association referees as judges. Journal of Law and Economics, 67:731–766. https:
 //doi.org/10.1086/731740.
National Basketball Association (2015). Official Rules of the National Basketball Association 2015–2016.
  https://ak-static-int.nba.com/wp-content/uploads/sites/3/2015/12/2015-16-NBA-Rule-Book.pdf. Edition
  stamp “10-01-2015, 10-02-2015, v1 10-21, v4 10-23, v5: 11-16 and 11-17”. Accessed 2026-10-10. Cited by rule,
  section and page.
National Basketball Association (2016a). 2015-16 points of emphasis memos – memo #10: Last two minute
  reports and making the call. https://official.nba.com/2015-16-points-of-emphasis-memos-memo-10-last-two
  -minute-reports-and-making-the-call. 25 February 2016. Accessed 2026-10-27.
National Basketball Association (2016b). NBA officiating last two minute report, February 19, 2016. https:
  //official.nba.com/nba-officiating-last-two-minute-report-february-19-2016. Accessed 2026-10-10.




                                                       27
National Basketball Association (2016c). NBA officiating last two minute report, February 23, 2016. https:
  //official.nba.com/nba-officiating-last-two-minute-report-february-23-2016/. Posted 24 February 2016.
  Accessed 2026-10-27.
National Basketball Association (n.d.). NBA last two minute reports: Frequently asked questions. https:
  //official.nba.com/nba-last-two-minute-reports-frequently-asked-questions/. Accessed 2026-09-29. The page
  describes the programme as it currently operates; no 2015-16 snapshot could be retrieved.
Neyman, J. (1938). Contribution to the theory of sampling human populations. Journal of the American
  Statistical Association, 33:101–116. https://doi.org/10.1080/01621459.1938.10503378.
Pelechrinis, K. (2023). Quantifying implicit biases in refereeing using NBA referees as a testbed. Scientific
  Reports, 13:4664. https://doi.org/10.1038/s41598-023-31799-y.
Pepe, M. S. (2003). The Statistical Evaluation of Medical Tests for Classification and Prediction. Oxford
  University Press.
Pepe, M. S. and Alonzo, T. A. (2001). Comparing disease screening tests when true disease status is ascertained
  only for screen positives. Biostatistics, 2:249–260. https://doi.org/10.1093/biostatistics/2.3.249.
Price, J., Remer, M., and Stone, D. F. (2012). Subperfect game: Profitable biases of NBA referees. Journal of
  Economics & Management Strategy, 21:271–300. https://doi.org/10.1111/j.1530-9134.2011.00325.x.
Price, J. and Wolfers, J. (2010). Racial discrimination among NBA referees. Quarterly Journal of Economics,
  125:1859–1887. https://doi.org/10.1162/qjec.2010.125.4.1859.
Rodenberg, R. (2011). Perception ̸= reality: Analyzing specific allegations of NBA referee bias. Journal of
  Quantitative Analysis in Sports, 7. Article 8. https://doi.org/10.2202/1559-0410.1326.
Rotnitzky, A., Faraggi, D., and Schisterman, E. (2006). Doubly robust estimation of the area under the
  receiver-operating characteristic curve in the presence of verification bias. Journal of the American Statistical
  Association, 101:1276–1288. https://doi.org/10.1198/016214505000001339.
Sabag, E., Morgulev, E., Raphaeli, M., and Bar-Eli, M. (2026). Teamwork among NBA referees: An analysis of
  three-person officiating mechanics and decision-making accuracy. International Journal of Sports Science &
  Coaching. Advance online publication, 2026-01-27. https://doi.org/10.1177/17479541251414618.
Sicilia, A., Pelechrinis, K., and Goldsberry, K. (2019). DeepHoops: Evaluating micro-actions in basketball using
   deep feature representations of spatio-temporal data. In Proceedings of the 25th ACM SIGKDD International
   Conference on Knowledge Discovery & Data Mining, pages 2096–2104. ACM. https://doi.org/10.1145/3292
   500.3330719.
sumitrodatta (2022). nba-alt-awards. GitHub repository, https://github.com/sumitrodatta/nba-alt-awards;
  file Historical/PBP Data/2015-16_pbp.csv (2015-16 NBA play-by-play, 1,230 games) at commit 95de210f
  (18 April 2022). Accessed 2026-09-25. No licence is stated in the repository; the underlying play-by-play is
  NBA.com’s. The SHA-256 of the file is given in the supplement (Section S13).
Tu, S. (2026). Incorrect non-call risk and review priority in NBA Last Two Minute reports. Applied and
  Computational Engineering, 246:199–209. https://doi.org/10.54254/2755-2721/2026.36459.
Zhou, X.-H. (1998). Correcting for verification bias in studies of a diagnostic test’s accuracy. Statistical Methods
  in Medical Research, 7:337–353. https://doi.org/10.1191/096228098676485370.




A      The two registrations and the deviation log
First registration. We registered the analysis plan (Section 5) on the Open Science Framework
on 2026-10-01 at 15:15:23 UTC (osf.io/sr243; OSF Preregistration template), archiving the
registration document, the three lists of play identifiers (confirmatory, sensitivity and pilot)
with their SHA-256 hashes, and the frozen analysis code analysis_code.tar.gz, unchanged
when the results were recorded; the archived files reproduce the registered hashes (supplement,
Section S13.2). We wrote the plan with prior access to the data, which the registered document
discloses item by item and the supplement summarises (Section S7.1). The registered analyses

                                                        28
used the archived code, and the deviation log records no deviation for this plan. The selection
comparison (supplement, Section S8) and every analysis added after registration are labelled
exploratory: additions, not deviations. One reading changed after registration: the plan read
the main test as bearing on whether the score carries information about fouling, and we read
it as a statement about ranking among the listed plays (Sections 1 and 4.5).
    Second registration (the follow-up). The follow-up’s plan (Section 5.7; supplement,
Section S9) was registered on 2026-10-01 at 17:25:30 UTC (osf.io/hnzdc), after every result of
the first plan was known and before any follow-up analysis was run. One reporting deviation is
recorded: the registered text states that the frozen code was uploaded as an archive, but it was
not. The registered text records the SHA-256 of that archive, analysis_code_stage2.tar.gz,
which the archive rebuilt after registration reproduces, so the omission affects where the code
can be obtained, not whether it is the code that ran (supplement, Section S13.2). The split by
score status and the end-game-situation filter were added afterwards and are exploratory. The
registered transport grid δ ∈ {−0.5, 0, 0.5} is symmetric; we define δ = logit ein − logit eout , as
the code implements it, so the registered envelope is unchanged. The follow-up’s registered
reading of its primary estimate is “more calls”; Section 5.7 reports it, notes that the crude call
rates disclosed in the registered text already implied its direction (supplement, Section S9.1),
and adds an exploratory filtered analysis that does not replace it. The second registration’s
text quotes the call model’s discrimination as 0.846 overall, the value before the fix of pitfall
7 (supplement, Section S4.7); the fixed model gives 0.841, and no analysis is affected. The
registered first-stage analyses ran after the first registration (15:15 UTC) and their results
were committed at 15:33 UTC; the second plan, its code and a dry run on permuted outcomes
were written and frozen between 16:28 and 17:13 UTC, with the first-stage results known, and
registered at 17:25 UTC.
    Post-hoc observations on registered ranges. That the registered false-call rates of
0.01–0.05 are incompatible with the 47 listed incorrect calls (Section 4.2) was observed after
the registered analyses. The registered envelope of the share called, [0.695, 0.886] (uncalled
true fouls per game [0.090, 1.219]), is archived here and in Table S47 as the registered record;
its upper end comes from the registered false-call rates of 0.01–0.05, which the listed calls
rule out (Section 4.2); nothing registered was recomputed. With false calls anchored on the
listed calls, the registered computation on the 24,522 bounds units (the review-scope segments,
including the 120 called segments the reports list as take or other fouls; 222 games, 617 called
segments) gives a share called of 0.694–0.790 over κ ∈ [0.6, 1] (0.640–0.818 with sampling) and
0.682–1.134 uncalled true fouls per game (0.575–1.407); on the population of the count bound
the same range is 0.68–0.78 and 0.76–1.27 per game (Section 3).
    Both registrations are under embargo until 2028-10-01. The journal’s referees can read
them through anonymised view-only links.


B     Data and code availability, licence and ethics
The review package. An anonymous review package has been made available to the journal’s
referees. It contains the derived tables (without tracking coordinates or referee identifiers), the


                                                29
analysis code with its lock file, and a provenance file that maps every table and figure citing a
computed result to the script, output and seed behind it; steps that need the tracking frames,
the report text or the public report table are included as code only (supplement, Section S13.2).
The package also holds the frozen code archive of the second registration, unchanged so that
its SHA-256 matches the registered value. The data-preparation package, which builds the
derived event tables and is pinned at a fixed commit, is the authors’ own; its name appears in
the frozen code of both registrations and of the review package’s stage-2 archive, it is not part
of the review package, and its repository and citation will be given on acceptance.
   The release package. On acceptance, the released derived data will form one folder
(98 MB) with its own README and a manifest, published with its repository and archive
identifiers. It differs from the review package in its file layout, its pseudonymised player fields
and its reduced columns, and contains no raw tracking coordinates, no official’s name, identifier
or token, and no comment text or player names. The supplement lists the files, the exclusions
and the steps to rebuild everything from the public sources (Section S13.1), and the provenance
file, with the result files, scripts and seeds of each table and figure, and the lock file (Section
S13.2).
   Licence and credit. The table of reports is taken from the community repository
atlhawksfanatic/L2M (atlhawksfanatic, 2025) under the MIT License; the NBA publishes the
reports, and the play-by-play is credited to NBA.com. Redistribution and officials: supplement,
Section S13.3. The derived tables’ licence, a takedown contact, a statement on consultation
with the league and archive identifiers follow on acceptance.
   Ethics and statements. The study uses public data only, infers no player’s intent, and
reports no official-level result (supplement, Section S13.3). No ethics review was required.
Informed consent: not applicable (public data). Research funding: none. Conflict of interest:
none. Author contributions: T.G., conceptualization, methodology, software, validation, formal
analysis, writing (original draft), writing (review and editing) and project administration; Y.Z.,
conceptualization, methodology, software, validation, data curation and writing (review and
editing).




                                                30
         Supplement to “Missed Fouls under Selective Review:
          What the NBA’s Last Two Minute Reports Identify”
                                Tianyu Guan∗              Yang Zhou†


Section, table and figure numbers without an “S” refer to the main text. Notation follows the
main text: D is the on-floor call (the registered documents write S), YL the league assessment
(written Y where no confusion arises), Y ∗ the foul in the rule’s sense, which enters only the
grading-error sensitivity, V the listing in a report, R the project’s retention of a listed play, W
the review scope, z = logit p̂(x) the calling score (the single index of the propensity model), κ
the completeness of the listing of missed fouls (Cohen’s kappa is written out in words), the
segment the unit of analysis (a proximity segment of an offence–defence pair), the play type the
text-defined type of a listed play, A1–A5 the assumptions of Section 4.1 of the main text, and
SA1–SA5 the registered secondary analyses (S1–S5 of the registered plan). The estimands of
the registered follow-up (Section S9) are written L1–L5 and B1–B5; the registered documents
write A1–A5 for L1–L5.
      How to use this supplement. Table S1 gives, for each key result of the main text,
the section and tables of this supplement that hold the detail. Sections S1–S6 describe the
identification argument, the data, the segments, the pitfalls, the simulations and the calling
model; S7 and S9 the two registered plans; S8 and S10 the exploratory analyses, grouped by
theme; S11–S14 the tracking noise, the pilot, the derived data and release, and the seasons.


S1       The identification argument: neighbours, estimands and
         comparisons
Section 4 of the main text gives the identification argument; this section places it among its
methodological neighbours and gives the details that the main text states in short.

S1.1      Methodological neighbours
The review structure — decisions observed on all units, correctness observed on a reviewed
subset that includes every positive decision, some of the negative ones, and only one context —
has close relatives in several literatures. Table S2 lists them with the assumption each makes
and the point at which this problem departs from it.


  ∗
     Department of Mathematics and Statistics, York University, Toronto, Canada, and TY Sports Analytics
Inc., Canada. ORCID 0009-0006-7268-7966. Corresponding author: tguan@yorku.ca.
   †
     TY Sports Analytics Inc., Canada. ORCID 0000-0001-9057-6713. yangzhou@tysportsanalytics.com.


                                                   1
          Table S1: Where the supplement gives the detail of each key result of the main
          text.

Result in the main text                         Main text               Supplement
Report-count bound on the share of true         Section 3               Section S10.1; Tables S43 and
fouls called, 0.777 [0.744, 0.806]; values by                           S46
completeness and the conditional scenario
Segment-level estimates (0.784 on linked        Sections 3 and 4.2;     Section S10.1; Tables S44 and
segments; prevalence 0.031; false-call rate     Table 6                 S45
0.0020) and the counts behind them
Registered levels (0.791) and envelopes;        Sections 3, 4.2 and     Sections S1.5 and S10.1; Tables
false calls anchored on the listed calls; the   4.6; Appendix A;        S46–S49
rule truth Y ∗                                  Table 6
Estimands, assumptions, comparisons built       Sections 2.4 and 4      Section S1; Tables S3 and S4
from the reports
Linkage of listed plays, the project’s          Sections 2.3, 4.2 and   Sections S2.1 and S10.2; Tables
retention, the labels of the listing model      6                       S50–S54
Segments, features, rule predicates and the     Section 5.1; Table 3    Sections S3 and S6; Tables
calling model (0.841)                                                   S7–S10 and S17–S19
Main test 0.469 [0.415, 0.526], secondary       Section 5.3             Sections S7.1–S7.5 and S7.9;
analyses and negative controls                                          Tables S20, S21, S23 and S27
Propensity slope 0.390 and cancelling ratio     Section 5.4             Sections S7.1, S10.2, S10.3 and
3.88 [2.22, 7.45]; the slope by foul type                               S10.5; Tables S27, S54, S57, S58,
                                                                        S62 and S64–S66
The information in the score by listing         Section 5.5             Sections S8.3–S8.5; Tables
mechanism (Table 4)                                                     S30–S35
Configuration contrasts R1–R3 and their         Section 5.6; Table 5    Sections S7.3, S7.7 and S10.5;
tipping points                                                          Tables S21, S24, S63 and S64
Registered follow-up, 1.331 [1.218, 1.454]      Section 5.7             Section S9; Tables S36–S42
Robustness of the main test, including the      Sections 5.3, 6 and     Sections S10.2 and S10.4; Tables
role-corrected rerun                            7.1                     S56, S57 and S61
Simulations                                     Section 4.7             Section S5; Tables S14–S16
Pitfalls                                        Section 7.3             Section S4; Tables S11–S13
The reports within 2015-16 and across           Sections 6 and 7.1      Section S14; Tables S71–S73
seasons
An independent review of the unlisted           Section 7.2             Section S10.6; Table S67
segments
Data, alignment, pilot, derived data and        Section 2.3;            Sections S2, S12 and S13; Tables
release                                         Appendix B              S5, S6, S69 and S70


               Table S2: Methodological neighbours of the selective-audit problem.

Line of work               What it assumes                        What differs here

Verification bias in       The classical corrections take        Same core structure — all positives
diagnostic testing         verification to depend on the test    verified, negatives partly — but the
(Alonzo and Pepe, 2005;    result and observed covariates        negative stratum is verified on an
Begg and Greenes,          only (missing at random given         unrecorded judgement of
1983; Pepe, 2003; Zhou,    test and x)                           materiality; plus a restriction to the
1998)                                                            review scope and possible
                                                                 incompleteness of the positive
                                                                 listing




                                                   2
Line of work               What it assumes                       What differs here

Non-ignorable             Verification may depend on the         Every positive decision is verified,
verification (Fluss       unobserved outcome; handled            so under completeness the
et al., 2009; Kosinski    with selection models carrying         propensity is identified without a
and Barnhart, 2003a;      sensitivity parameters, identified     model for the verification of
Liu and Zhou, 2010;       by parametric assumptions, or          negatives; the non-ignorable
Rotnitzky et al., 2006);  bounded over every value the           selection of negatives by materiality
missing not at random     unverified outcomes could take         is handled through completeness
(Scharfstein et al.,      (the test ignorance region of          and tipping points, in the spirit of
1999)                     Kosinski and Barnhart, 2003b);         the sensitivity analyses of Rotnitzky
                          the count bound and the                et al. (2006); the count bound of
                          completeness κ are their case          Section 3 of the main text is the
                          with every positive verified, κ        upper end of an ignorance region
                          being their selection parameter π2
Screen-positive designs Only screen-positives are verified:      The listed missed calls play the part
and the empirical         absolute sensitivity and specificity   of completely ascertained misses:
sensitivity of screening  are not identified, but in a           completeness is the counterpart of
programmes (Day,          comparative design the relative        complete ascertainment, and the
1985; Lange et al., 2023; true- and false-positive rates are;    propensity is read conditionally on
Pepe and Alonzo, 2001; complete registration of the              the calling score
Schatzkin et al., 1987;   cancers that surface between
Thomas et al., 2018)      screens supports the empirical
                          sensitivity, and reading that as
                          the test’s sensitivity needs further
                          conditions on the follow-up
                          interval and the course of the
                          disease
Two-phase sampling        The validation subsample is            The design for negatives is
with an internal          drawn by a known design                unknown; the estimator avoids
validation sample                                                needing it by using only the
(Breslow and Cain,                                               positives
1988; Neyman, 1938)
Positive–unlabeled        Labelled positives are a random        The propensity depends on x by
learning under SCAR       sample of positives: a constant        construction — its dependence is
(Elkan and Noto, 2008); labelling propensity;                    the object of study
presence-only data        presence-only models take the
(Ward et al., 2009)       prevalence from outside
Positive–unlabeled        The propensity depends on x;           The propensity is estimated from an
learning under SAR        identified with extra assumptions      external review of the positives,
(Bekker et al., 2019;     or a known propensity; under an        under a completeness assumption
Gerych et al., 2022;      assumption that labelling              on that audit
Kato et al., 2019;        preserves the order of the class
survey: Bekker and        probability, a score with that
Davis, 2020)              order can be recovered




                                                  3
 Line of work               What it assumes                     What differs here

 Selective labels (Arnold   Outcomes are observed only for      Outcomes are observed for both
 et al., 2022; Kleinberg    one decision (e.g. defendants who   decisions, but only inside the review
 et al., 2018; Lakkaraju    were released); quasi-random        scope and selectively for negative
 et al., 2017;              assignment, or bounds when the      decisions
 Rambachan, 2024;           strength of selection is limited
 Rambachan et al.,
 2026)
 Trusted-subset             A small trusted set drawn at        The trusted set is not random
 correction of noisy        random estimates the corruption     (review scope, materiality); the
 labels (Hendrycks          matrix                              false-positive rate is not estimated
 et al., 2018)                                                  from the trusted set, but because
                                                                every call is listed it is estimated at
                                                                about 0.002 per non-foul segment,
                                                                under the linkage assumptions of
                                                                Section 4.2 of the main text, for any
                                                                completeness of at least 0.1
 Grading human              Decisions are graded against        The misses are revealed by the
 classifiers against        outcomes revealed afterwards;       league’s review, and only those it
 misses found later         quasi-random assignment             judges material
 (Chan et al., 2022;        separates skill from threshold
 Mullainathan and
 Obermeyer, 2022)
 Audits with known          A random audit stream beside a      The league’s listing has no known
 inclusion probabilities    targeted one gives                  inclusion probabilities, hence
 (Henderson et al., 2023)   design-unbiased estimates           completeness and tipping points
 Partial identification     Bounds under weak, stated           Bounds over the false-call rate, the
 (Imbens and Manski,        assumptions; confidence regions     completeness of the listing and the
 2004; Manski, 2003;        for the bound or for the            transport outside the review scope;
 Manski and Molinari,       parameter; prevalence under         tipping points as the summary; the
 2021; Stoye, 2022;         selective testing                   interval reported for the count
 Vansteelandt et al.,                                           bound is a sampling interval of the
 2006)                                                          bound, not of the share


S1.2     Estimands and their reporting devices
Table S3 lists the quantities that organise the analysis, whether each is identified, and how it
is reported. YL is the league’s assessment: whether the league, had it reviewed the segment,
would grade it a foul — on a listed play the assessment recorded, on an unlisted segment the
assessment the league would have given; R is whether the project retains a listed play for
analysis (usable pre-play tracking, a linked segment, not a pilot play); the calling probability
p̂(x) is out of fold, and the calling score z = logit p̂(x) is the single index of the propensity
model.




                                                  4
        Table S3: Estimands, their identification status, and the reporting device for
        each.

Quantity          Definition           Identified?                    Reporting device
Calling           P (D = 1 | x)        Yes: D is observed on          Cross-fitted model on all
probability                            every segment                  proximity segments (Section 5.1 of
p(x)                                                                  the main text); recalibrated on
                                                                      the review scope
Calling           P (D = 1 | YL =      The report counts bound        Count-based share; slope with a
propensity e(x)   1, x), inside W      the play-level overall share   game-clustered interval; INC
                                         play
                                       ηW     from above whatever     reweighted by 1/κ; tipping points
                                       the completeness, attained     ρ∗ and γ ∗
                                       under A1; the conditional
                                       propensity e(z) is
                                       estimated under the
                                       stated assumptions: under
                                       A1 among listed true fouls,
                                       given A5 and retention
                                       (Section 4 of the main
                                       text)
Foul prevalence   P (YL = 1 | x),      Under A1 (Section 4.2 of       Segment-level estimate;
π(x)              inside W             the main text); in the         model-based gradient
                                       segment data estimated         (Sections S8.4 and S8.5); bounded
                                       under linkage assumptions      below (Section S10.1, Table S46)
                                       (Section S10.1); as a
                                       function of x,
                                       (p − f )/(e − f )
False-call rate   P (D = 1 | YL =      Under A1 (Section 4.2 of       Segment-level estimate; the
f (x)             0, x)                the main text); in the         registered grid’s values 0.01–0.05
                                       segment data estimated at      excluded (Section S10.1)
                                       about 0.002 per non-foul
                                       segment for any κ ≥ 0.1,
                                       because every call is listed
                                       (Section S10.1)
Completeness      P (V = 1 | D =       No                             Registered grid {0.6, . . . , 1},
κ(x)              0, YL = 1, x, W )                                   extended to 0.3 (exploratory)
Project           P (R = 1 | V =       Yes, by assessment; along      Retention weights for the
retention R       1, assessment)       the score only for usability   model-based levels (Section S10.2)
Transport δ       logit e(x) −         No                             Grid δ ∈ {−0.5, 0, 0.5};
                  logit eout (x);                                     whole-game extrapolation in
                  positive for a                                      Section S7.7
                  lower propensity
                  outside W
Grading error     Y ∗ against YL :     No                             Sensitivity analysis (Section S1.5)
                  listed misses
                  that are not
                  fouls by the rule;
                  false calls
                  graded correct;
                  uncalled fouls by
                  the rule graded
                  correct non-calls




                                                     5
S1.3    The assumptions in detail
The main text states A1–A5 and what each kind of conclusion needs (Section 4.1 of the
main text). Four details complete them. A2. Because every call is listed, the false-call
rate is identified under A1, at about 0.002 per non-foul segment, and stays small under any
completeness that is not extreme; the registered models’ f = 0 is an approximation. The
ratio of incorrect calls to listed non-fouls has a selected denominator and estimates nothing.
The registered sensitivity grid of f , {0, 0.01, . . . , 0.05}, is infeasible above zero: the non-foul
segments of the scope number N − C − M/κ — the segments, less the called true fouls C
(false calls stay in the non-foul denominator) and the M/κ uncalled true fouls implied by the
M listed misses — which falls as completeness falls, from about 23,800 at κ = 1 to 7,577 at
κ = 0.01, where the 47 incorrect calls give a rate of 0.0062, so a constant rate of 0.01–0.05 is
incompatible with them for any completeness of at least 0.01, a post-hoc observation from the
same reports; the envelope that rests on it is in Section S10.1, and Figure S9 hatches that
part of the grid. A5. Retention, measured without conditioning on x, differs by assessment —
0.753 of the correct calls against 0.641 of the missed calls — which is why weighted sensitivity
analyses are reported; the registered sensitivity analyses also weight by the inverse probability
of being usable and linked and repeat the analysis on the sensitivity sample of Table 1 of the
main text, with features computed at the pair’s closest approach for the plays that do not link.
The model-based levels need the single-index propensity with its linear logit and a completeness
that is constant or log-linear in the score; without this the fitted ẽ is a projection that can fall
below e over part of the support. Months and groups. A completeness that differs between
months is uniform in no useful sense if the months’ score distributions differ too, which is
why month fixed effects are checked (Section S14.2); and the score-adjusted tipping ratio for a
difference between groups needs, besides the ratio of completeness and equal relative retention,
a completeness gradient in the score that is common to the groups or log-linear.

S1.4    Reading comparisons built from the reports
Table S4 gives, for each metric built from the reports, the assumption it needs and whether
the reviewers’ selection of non-fouls enters it; Section 4.4 of the main text states the argument
and gives its core rows. Two points complete it. The accuracy of calls, CC/(CC + IC), rests
on the rule that every call is reviewed; the listed incorrect calls are recorded values for YL ;
for Y ∗ they are a lower bound — overturning a call needs clear and conclusive evidence —
only if no call graded incorrect was in fact correct, and the under-listing is carried as a factor
m ∈ {1, 1.5, 2} (Section S1.5). And a comparison across foul types built from true fouls alone,
though free of the selection of non-fouls, still inherits any difference in the review’s grading
standard between types (Section S10.5). The registered home-court example uses e and is of
the unaffected kind.

S1.5    Grading error
Whether the assessments are right by the rule, Y ∗ , has three parts, none of which the data
identify (Section 4.6 of the main text). First, if a share ε of the listed missed calls are not fouls

                                                  6
           Table S4: Metrics built from the reports inside the review scope, the assumption
           each needs, and whether the reviewers’ selection of non-fouls enters it.

  Metric               Composition        Assumption needed        Affected by the selection of
                                                                   non-fouls?
  Accuracy of calls    CC / (CC + IC)    Every call is reviewed    No. The clear-and-conclusive
                                         (the programme’s rule)    standard may under-list
                                                                   incorrect calls; carried with the
                                                                   under-listing factor
                                                                   m ∈ {1, 1.5, 2} (a judgement,
                                                                   not an estimate)
  Share of true        CC / (CC +         Completeness (A1) for    No. Affected only through the
  fouls called, e      INC)               the level; an upper      completeness of the listing of
                                          bound without it         missed fouls; a comparison
                                                                   between groups only through
                                                                   its ratio between them, checked
                                                                   with ρ∗
  Missed calls per     INC count /        Completeness (A1)        No; the level scales with the
  game                 games                                       completeness of the listing
  Share of listed      INC / (INC +      The same κ/q in the       Yes. Example: the missed-call
  non-calls that       CNC)              groups compared           share of listed non-calls by
  were missed calls                      (odds); κ = q to read     category of play (Tu, 2026),
                                         the share as a miss       which as a comparison across
                                         rate                      categories needs the same κ/q
                                                                   in each
  Accuracy or error    (CC + CNC) /       A model of how           Yes
  rate of all listed   all, or (IC +      non-fouls are listed
  records              INC) / all


by the rule, the share of true fouls called with respect to Y ∗ is understated and the prevalence
and the missed fouls per game are overstated, and a comparison between groups needs the
same ε in each. Second, a call graded correct may be a false call by the rule; we carry this
as an under-listing factor m ∈ {1, 1.5, 2} for the incorrect calls, a judgement introduced after
registration, in an envelope in which the correct calls are down-weighted in the propensity
fit by the expected share of rule false calls at their score (Table S46, Panel B; Table S49): m
lowers the share called by about 0.01–0.02 and leaves the missed fouls per game essentially
unchanged (within 0.001). The column of Table S49 with m = 1 is the anchored registered
computation archived in Appendix A of the main text; the columns with m > 1 are this
grading-error scenario, which takes the share down to 0.675. Third, an uncalled contact that
is a foul by the rule but on inconclusive video is graded a correct non-call — a gap between
YL and Y ∗ , not a failure of completeness, by an amount the data do not bound.


S2     Alignment, play types and usability
S2.1    The report table and the two linking paths
The report table. The community-maintained table of the reports (repository atlhawksfanatic/
L2M, commit 330ab64a, file L2M_stats_nba.csv in its folder 1-tidy/L2M) holds, for the 2015-
16 regular season, 410 games and 6,277 listed plays — 2,296 CC, 3,086 CNC, 593 INC and


                                                  7
106 IC, with 196 plays carrying no assessment, which are excluded from every analysis; 5,428
rows are fouls. The play-by-play of the 1,230 regular-season games carries the calling official’s
name in 99.4 % of foul descriptions, stripped at load time and replaced by a private token; its
clock is recorded in whole seconds, so every matching window allows at least one second of
rounding. The derived event tables of the data-preparation layer — clock stops, foul alignment,
possession ledger, screen candidates, team-foul state — are listed with their validation in
Section S13.
   The review criterion of 2015-16. The 2015-16 report pages cover games “. . . which
were within five points at the two-minute mark (and during overtime, where applicable)”
(Section 2.1 of the main text), a criterion that has applied in another form since 2017-18. The
play-by-play reproduces it exactly: a game is flagged if the absolute score margin is at most
five points at the 2:00 mark of the fourth period or of any overtime period. The rule flags
406 games, all 406 have a report, and no flagged game lacks one; the four remaining reports
belong to games six to ten points apart at 2:00 that later came within three, which we read as
league discretion. Within a report game, 47 % of the overtime rows carry a clock above 2:00,
the earliest at 4:59, whereas the fourth-period rows stop at 2:00, so the 2015-16 reports cover
whole overtime periods, unlike the league’s current description, and the review scope is defined
accordingly. The review scope is therefore determined by which games have a report, observed
for every game, and by the period and the clock; selection into it is not a source of unobserved
confounding. Every call inside the scope is listed, because a call produces a stoppage and a
play-by-play record; non-calls are listed selectively, by a materiality judgement that is not a
rule that can be applied to the data (Section 4 of the main text).
   Path 1: called plays. A CC or IC row is matched to a play-by-play foul in the same
game and period whose clock lies within 2 s of the report’s clock and whose fouling player is
the report’s committing player (normalised full name, surname as fallback); ties are broken by
the fouled player and then by the clock difference, one-to-one within a game. Of 1,915 called
fouls in the season’s reports, 99.1 % match (shooting fouls CC 98.7 %, IC 100 %; personal
fouls 99.5 %, 97.3 %; offensive fouls 96.7 %, 100 %); full names agree in 99.7 % of matches, the
disadvantaged player is the fouled player in 95–100 %, and the median clock difference is 0.0–0.3
s. The play-by-play sub-type then supplies a distinction the reports lack: the report types
fouls as personal, shooting, offensive, loose-ball or take, whereas the play-by-play separates
charges and blocks (report “personal” ↔ play-by-play personal 609, take 360, personal block
29; “shooting” ↔ shooting 555, shooting block 19; “offensive” ↔ offensive 47, charge 18).
Thirty-five non-called rows have a play-by-play foul by the same committing player within 2 s;
inspection shows these to be different plays close in time (for example a non-call on a screen
followed by a take foul), and the alignment does not snap them to the call.
   Path 2: non-called plays. CNC and INC rows have no play-by-play anchor. They are
located directly in the tracking by searching the running-clock frames whose game clock lies in
[t − 1 s, t + 2 s] around the reported time t for the two named players and anchoring on their
closest approach (Section S4, pitfall 6, explains why the clock value itself cannot serve as the
anchor; the tolerance accommodates report clocks that are given to a tenth of a second but are
frequently whole seconds). Whether the search finds a proximity segment is reported separately


                                               8
by assessment: among usable rows, 88.7 % of CC, 87.3 % of CNC, 82.1 % of INC and 95 % of
IC plays link to a segment; the INC–CNC difference is not significant at conventional levels (p
≈ 0.11) and is handled by inverse-probability weights in the sensitivity analyses. Section S10.2
classifies the rows that do not link by the reason they fail, over all listed rows rather than the
usable ones. The registered plan keeps a sensitivity sample in which unlinked plays receive
features computed at the pair’s closest approach regardless of the segment rule. Because the
calls are linked by Path 1 and the non-calls by Path 2, an exploratory re-linking of the calls
by Path 2 was run (Section S10.2): 433 of the 445 CC records link, 416 of them to the same
segment as by Path 1.

S2.2     Play types
The composition of the assessed plays by play type and assessment is in Table S5. Play types
are assigned by a priority rule — violation, take foul, non-contact foul, screen (by wording),
shooting (by report type), block/charge (by wording), loose ball, other — and serve as strata
and as secondary-analysis subsets; the confirmatory sample itself is defined by call type and
tracking-derived usability only (pitfall 3, Section S4.3). The two play types assigned by wording
are themselves assessment-dependent, as any text-derived label is: among foul rows the word
“screen” appears in 25.1 % of CNC and 21.2 % of INC comments but in 2.4 % of CC and
4.2 % of IC comments (the “pick” wording of later seasons does not occur in 2015-16), and
the block/charge wording is far more common in correct non-calls than in missed calls. The
screen subset is therefore used only in a secondary analysis, with the caveat stated there,
and the block/charge wording defines no tested subset. Two features of the table shaped the
design. Block/charge situations, the most rule-like category, are not a report category: the
reports almost never grade a missed block/charge as INC (one in the intersection, six in the
whole season), and the situation appears inside shooting and personal rows. Screens are the
second-largest source of missed calls and are governed by one of the most geometric rules in
the book. The registered main test therefore pools all contact fouls, with shooting fouls and
screens as a secondary subset.
    In the confirmatory rows, 12 plays link to a segment whose play-by-play foul is a take foul;
they are excluded from every registered statistic at analysis time (assumption A4). By the
league’s assessment 9 of them are calls and 3 are non-calls, so the main test loses at most three
rows. A related check is descriptive only: 16 of the 1,213 linked non-calls (1.3 %) link to a
segment that also carries a later play-by-play foul on the same pair, 0.2–9.9 s after the closest
approach; features never use the call label, so nothing follows for the analysis. For comparison,
the full season’s reports contain 105 shooting INC, 98 screen INC and about 406 contact INC
in total; the half-season coverage of the public tracking costs more than half of the missed
calls.

S2.3     Usable pre-whistle tracking
Because features are computed only before the whistle, a play is usable only if the seconds
leading into it are tracked. For each contact-foul row we measured the share of the 2 s of


                                                9
           Table S5: Assessed plays in the 223 intersection games by play type and
           assessment, and the contact-foul play types in the confirmatory and sensitivity
           samples.

         Play type                                    CC    CNC   IC   INC    blank    Total
        223 intersection games, all assessed plays
        Shooting                                      285   541   27     46       6     905
        Other personal (reach, hold, off-ball)        194   319   11     56      16     596
        Screen (by wording)                            29   343    2     33       3     410
        Loose ball                                     57   129    5     34       9     234
        Block/charge (by wording)                      26   143    2      1       0     172
        Take fouls (removed)                          376     2    0      2       1     381
        Non-contact fouls (removed)                     6     7    0     16       3      32
        Other fouls (removed)                           4     2    1      1       0       8
        Non-foul plays: turnovers (200), instant      247    55    7     41      65     415
        replays (156), violations (36), stoppages
        (22), ejection (1) (removed)
        Confirmatory sample (1,704)
        Shooting                                      211   415   22     29        0    677
        Other personal                                153   233   10     38        0    434
        Screen                                         24   247    1     16        0    288
        Loose ball                                     44   101    4     25        0    174
        Block/charge (by wording)                      21   108    1      1        0    131
        Sensitivity sample (1,948)
        Shooting                                      238   462   24     31        0    755
        Other personal                                173   274   10     47        0    504
        Screen                                         27   287    1     26        0    341
        Loose ball                                     50   119    4     26        0    199
        Block/charge (by wording)                      23   124    1      1        0    149


running clock before the reported time in which all ten players and the ball are tracked: the
median is 0.89, the lower quartile 0.67, and 9 % of plays are entirely absent from the tracking.
A play is usable if this share is at least 0.5; short holes of up to 0.4 s are interpolated in the
feature computation. At this threshold the usable share is balanced across assessments — CC
88 %, CNC 87 %, IC 85 %, INC 89 % — whereas at a threshold of 0.9 it is not (CC 45 %
vs CNC 51 %; odds ratio 0.77, p = 0.005, game-clustered) and about half the data would
be lost. Thresholds of 0.75 and 0.9 are kept as sensitivity analyses with inverse-probability
weights by assessment and play type. At the registered counts the 95 % confidence interval of
the main-test AUC was expected to have a half-width of about 0.058, and the probability of
declaring geometry informative under the registered rule is about 0.41 if the true AUC is 0.70
and about 0.95 if it is 0.75.

S2.4    Validation of the text extraction
The body part named in a report’s comment stratifies the listed true fouls in the negative
control N1 (Table S23). It is extracted by rules tuned on 100 comments and validated on
100 held-out comments of the 2015-16 season (30 CC, 30 INC, 30 CNC, 10 IC; assessment
hidden; disjoint from the tuning set), labelled by one of the authors. The label is the part of
the disadvantaged player that was contacted — arm, body, head, leg, multiple or none — and



                                                 10
the committing player’s own limb is not counted. The held-out labels were: none 65, arm 19,
body 10, head 4, multiple 1, leg 1.

           Table S6: Agreement of the rule extraction with held-out human labels, rules
           as they stood before the labels were seen.

        Measure                                                         Value
        Exact agreement, six classes                                    94 %
        Cohen’s kappa, six classes                                      0.88
        A part is named (yes/no): precision / recall / kappa            0.97 / 0.89 / 0.89
        Arm: precision / recall                                         1.00 / 0.84
        Body: precision / recall                                        1.00 / 0.90


   The six disagreements were plural forms, a possessive construction, the committing player’s
forearm (a definitional case) and “pivot foot” read as a contact point. The rules were then
fixed for these patterns; the fix changed the body-part value of 110 of the season’s 6,277
rows and no play-type label, and the in-sample agreement after the fix is not reported as
validation. N1’s sensitivity analysis propagates the held-out confusion matrix through the
stratified comparison. The other text flags (“incidental”, “legal guarding position”, “screen”)
are extracted by keyword, are not separately validated, and never define a sample.

S2.5    Related work in detail
Section 2.2 of the main text places the study among studies of referee decisions; their findings
are as follows. From box-score counts and outcomes, Price and Wolfers (2010) related foul
rates to the racial composition of the crew and the player, Price et al. (2012) documented
patterns favouring the home team, the trailing team and the extension of playoff series, and
Rodenberg (2011) found no systematic bias by individual officials. From the reports, Deutscher
(2015) found in the first season of assessments no evidence of bias toward home teams, star
players, race or losing teams; Gong (2022) found no home-court difference in the empty
arenas of 2020-21; Pelechrinis (2023) reported a pattern favouring home teams from 2015
to 2022, strongest in the playoffs; Belasen et al. (2025) related the assessments to betting
lines; Sabag et al. (2026) found decisions taken from an official’s secondary coverage area
over-represented among erroneous ones; and Tu (2026) modelled, on 42,114 listed non-calls
from seven later seasons, the probability that a listed non-call is assessed a missed call. Mocan
and Osborne-Christenson (2024), with the officials identified from video in the reports of
2015–2019, find same-race favouritism in incorrect non-calls but not in calls, and find that
incorrect calls, not incorrect non-calls, lower an official’s chance of playoff assignments. In
other sports, accuracy has been measured on a selected set of decisions: umpire bias appears
where decisions are not monitored (Parsons et al., 2011), challenges select the line calls that
are verified in tennis (Abramitzky et al., 2012), and video-assistant accuracy is measured on
checked incidents in football (Spitz et al., 2021); where pitch tracking defines the strike zone,
status bias is measured directly (Kim and King, 2014). Late in close games officials are said to
swallow the whistle (Moskowitz and Wertheim, 2011). On tracking, defensive assignments,
screens and drives have been detected from centroids without supervision (Keshri et al., 2019),


                                               11
scorekeepers’ assists and blocks have been adjusted for scorekeeper bias with tracking context
(van Bommel and Bornn, 2017), the models are reviewed in Terner and Franks (2021), and
NBA video with foul labels is available for action recognition (Xu et al., 2024). Optical tracking
of players and the ball at 25 Hz has been available to teams since 2013-14, and the first half of
2015-16 is, to our knowledge, the only part that became public.


S3     Proximity segments, features and rule predicates in full
S3.1    Threshold choice and the threshold sensitivity inputs
A segment is labelled called if a play-by-play contact foul by or on its pair has its aligned
time within the interval from 2.5 s before the segment’s start to 0.5 s after its end, matched
one-to-one and nearest first. The segment thresholds (enter at 3.0 ft, leave at 4.0 ft) were chosen
on a 25-game development set by the recall of called contact fouls: 78.4 % with thresholds of
2.5/3.5 ft and matching at the closest approach, 82.3 % with the same thresholds and overlap
matching, and 86.5 % with 3.0/4.0 ft and overlap matching, which is 90.0 % of the fouls whose
play is tracked at all (3.9 % have no tracking); widening the matching interval to 5 s adds
1.4 percentage points at the cost of catching earlier, unrelated segments. Run over the 631
usable games, the detector yields 1,052,162 segments and recovers 87.3 % of the 24,421 called
contact fouls (86.8 % of all 25,351 called fouls when the take, inbound and away-from-play
types are pooled in); by sub-type, shooting fouls 87.7 %, personal fouls 87.3 %, loose-ball fouls
85.6 %, offensive fouls 85.1 %, charges 89.0 %, shooting blocks 90.6 %, personal blocks 90.4 %,
take fouls 75.5 % and inbound fouls 25 %. Table S7 gives the inputs of the two registered
threshold sensitivity analyses (2.5/3.5 ft and 3.5/4.5 ft), all computed with play-by-play labels
only. Tightening the thresholds loses segments, recall and — unevenly — assessed plays: at
2.5/3.5 ft the linkage rate of missed calls falls further than that of correct non-calls, so the
gap between the two classes widens from 5 to 9 percentage points.
    Labels, the construction asymmetry and the kinematics. The contact fouls that
label a segment are the shooting, personal, loose-ball, offensive, charge and block fouls and
also the away-from-play, inbound, clear-path and flagrant fouls, which label 111 of the called
segments; double personal fouls (21 in the tracked games) label none, so a segment at such a
play counts as uncalled, and segments matched to take fouls are labelled and then excluded
from the calling model.
    The segment itself, however, is delimited on the whole approach: its boundaries and its
closest approach are known only once the run has ended, and because the detector uses
running-clock frames only, a call, which stops the clock, often cuts the run short — among all
called segments the whistle comes within 0.01 s of the segment’s last frame in a quarter and
within 0.30 s in half. The closest distance and the duration are therefore taken over a run
that the call can shorten; this is an asymmetry of construction, not a read of frames after the
whistle. Two exploratory checks probe its effect — uncalled segments cut like called ones at a
pseudo-whistle, and the calling model refitted without the closest distance and the duration
— and are reported with pitfall 1 (Section S4.1, Tables S12 and S13): the main test and the


                                                12
                                      Table S7: Inputs of the segment-threshold sensitivity analysis (play-by-play
                                      labels only). The confirmatory-rule sample is the sample that the registered
                                      inclusion rules produce at each threshold, pilot plays excluded and before the
                                      take-foul exclusion. The close-late window is the population of the registered
                                      close-late feature (18,824 segments at the primary thresholds); the review scope
                                      holds 20,672, 24,513 and 27,722 segments at the three thresholds

     Enter / exit             Segments        Called-foul    Usable plays linked: INC   Confirmatory-rule sample:        Calling-model AUC: all /




13
     threshold                                recall         / CNC / CC                 INC / CNC / CC / IC              close-late window / review
                                                                                                                         scope / contested on-ball drives
     3.0 / 4.0 ft (primary)   1,052,162       86.8 %          82.1 / 87.3 / 88.7 %      109 / 1,104 / 453 / 38           0.841 / 0.780 / 0.793 / 0.622
     2.5 / 3.5 ft             873,970         82.3 %          75.5 / 84.5 / 83.3 %      100 / 1,069 / 425 / 36           0.828 / 0.769 / 0.786 / 0.605
     (registered
     sensitivity)
     3.5 / 4.5 ft             1,204,804       89.0 %          84.8 / 89.4 / 90.6 %      113 / 1,131 / 463 / 39           0.854 / 0.797 / 0.806 / 0.640
share of true fouls called are stable, under both checks the slope stays positive: 0.48–0.53 with
the uncalled segments cut like called ones, 0.44–0.45 without the closest distance, and 0.39,
unchanged, without the duration alone; and the checks do not show that the asymmetry of
construction must lower the calling model’s discrimination in general.
   Kinematics are causal by construction — a trailing five-frame mean, backward differences,
holes of at most 0.4 s interpolated, merged frames missing — and pitfall 7 (Section S4.7)
records why “causal” had to be enforced by a test; a registered variant recomputes the features
from every fifth frame and loses nothing (Section S3.2).
   An example. Figure S1 shows one proximity segment from a listed play.


        Last 3 s before the window end;                                                       pair distance
                                                         10.0
       dots: positions at the window end                                                      contact thresholds 3.0 / 4.0 ft
                                                               7.5
                               ball
                                                  ft
                               defender                        5.0
                               offensive player
                                                               2.5

                                                               0.0
                                                               25
                                                                           defender speed
                                                               20
                                                                           offensive player speed
                                                   ft/s | ft




                                                               15          ball height (ft)

                                                               10

                                                                5

                                                                0
                                                                 −3.0   −2.5   −2.0    −1.5    −1.0   −0.5    0.0    0.5        1.0
                                                                                     s from the window end
                                                                     (here the closest approach = estimated whistle onset)
                                                                                    shaded: feature window;
                                                                        no tracking frames after the whistle (dead ball)



           Figure S1: A proximity segment from a play the league has assessed: a
           shooting foul in the last two minutes of the fourth quarter, assessed as a correct
           call; one of the 50 pilot plays, which are excluded from every registered test.
           Left: the half court with the paths of the defender (the committing player,
           red) and the offensive player (the shooter, blue) over the three seconds before
           the window end, the ball dashed and the other eight players faded; the dots
           mark the positions at the window end. Right, on the same time axis: the pair’s
           centroid distance with the thresholds 3.0 and 4.0 ft (top), and the two players’
           speeds, computed causally as in the features, with the ball height (bottom).
           The feature window [−1 s, 0] is shaded. In this play the window end is the
           closest approach and coincides with the estimated whistle onset, and the feed
           has no frames after it: the dead ball of pitfall 1.



S3.2    Sampling rate: 25 Hz segments, 5 Hz features
The design assumed that contact is an instantaneous event and that a 5 Hz version of the
data would lose it, which is why the segments are built at 25 Hz. The registered plan
nevertheless repeats the analysis at 5 Hz, and the input to that sensitivity analysis contradicts
the assumption: with the 25 Hz segments kept, features recomputed from every fifth moment
(time windows converted, the closest distance taken over the 5 Hz frames) and the calling


                                                           14
model refitted, the model’s out-of-sample discrimination is 0.840 overall, 0.806 inside the
review scope, 0.793 inside the close-late window and 0.631 on contested on-ball drives, against
0.841, 0.793, 0.780 and 0.622 at 25 Hz on the same populations; on one game the 5 Hz and 25
Hz features correlate at 0.96–1.00, the only clear exception being the upward-motion proxy
(0.56). No assessed play is lost at 5 Hz: the 1,692 analysed records that have an out-of-fold
score at 25 Hz have one at 5 Hz as well; 22 of them have a segment shorter than one 5 Hz
step, so their closest distance is missing at 5 Hz and is imputed with a missing indicator, as
the registered plan provides for missing values. For whether a contact is called, the higher rate
adds nothing; the registered 5 Hz variant of the main test is in Table S27.

S3.3     Features

              Table S8: Features of the calling model. Windows are relative to tend .

 Feature              Definition                                         Observed or proxy for

 d_min                Minimum centroid distance in the segment           Proxy for body contact
                      (merged frames excluded); except in the few
                      segments whose window a whistle cuts
                      (0.0075 % of uncalled segments, none of the
                      called), it equals the distance at the window
                      end
 closing_speed_       (Mean pair distance over                           Observed rate of approach
 pre                  [tend − 0.32, tend − 0.16] s minus distance at     before contact
                      tend ) / 0.24 s; positive = approaching
 def_speed05, def_    Defender’s mean speed over the last 0.5 / 0.3 s    Observed; proxy for “set”
 speed03
 def_into_path        Mean over the last 0.5 s of the defender’s         Proxy for moving toward
                      velocity projected, frame by frame, on the         the opponent at contact
                      defender→offensive-player direction
 def_dist_hoop,       Defender’s distance to the attacked basket;        Observed (centroid)
 def_in_paint         inside the paint, at tend
 off_has_ball         Ball within 3 ft of the offensive player at tend   Proxy for possession
 off_speed_to_        Offensive player’s velocity component toward       Proxy for a drive on a
 hoop, off_direct_    the basket; that component ≥ 0.7 of speed          direct path
 path
 b_z, p3_upward       Ball height; ball rising over three consecutive    Proxy for the ball close to
                      frame-to-frame increments (four frames, 0.12 s)    the offensive player and
                      while within 3 ft of the offensive player          rising (a dribble rebound,
                                                                         a gather or the start of a
                                                                         shot); the 8-ft variant
                                                                         reads the ball high and
                                                                         rising, the late phase of a
                                                                         shot or a pass
                                                                         (Section S3.4)




                                                 15
 Feature              Definition                                        Observed or proxy for

 scr_non_along_       The screener’s speed less its positive            Off-path motion proxy,
 speed                component along the screened defender’s           not a ruling on legality
                      direction of travel (0.3 s means); no relative
                      position, closing speed or path
 screen_              Matched screen candidate within 1.5 s and its     Features only, never the
 candidate, scr_      summaries; zero with an indicator when none       sampling frame
 moving, on_ball,                                                       (Section S4, pitfall 5)
 screener-motion
 summaries
 Segment duration     Time from the segment’s start to the window       Observed
                      end, tend − tstart ; a call can shorten the run
                      (Section S4.1)
 clock_at_end,        Game and shot clock at tend                       Observed (context)
 shot_clock_
 filled, period,
 overtime
 score_margin_        Offence’s margin at the start of the possession   Observed (context)
 offense_start
 def_team_fouls,      Defence’s team-foul state at the window end,      Observed (context)
 def_in_penalty,      from the play-by-play (fouls booked at or
 def_fouls_to_        before the window end; in 2.5 % of called
 give                 segments the call itself is counted,
                      Section S10.5)
 def_is_home          Defender’s team is the home team                  Observed (context)
 in_l2m_window        Period ≥ 4, clock ≤ 2:00, and an absolute score   Observed (context): the
                      margin of at most 5 at that period’s 2:00 mark    close-late indicator. It is
                                                                        not the review scope,
                                                                        which covers whole
                                                                        overtime periods and is
                                                                        defined by which games
                                                                        have a report; the feature
                                                                        keeps its registered
                                                                        definition


   Roles are assigned per play type so that the same name means the same thing: for an
on-ball contact the “defender” is the player guarding the ball handler; for a screen the pair is
the screener and the screened defender, and the screen-specific features describe the screener’s
motion relative to the defender’s path. The pilot showed why this matters: with a role-agnostic
definition the “defending player” of a screen is the screened player, and the semantics of the
defender’s speed flip between play types. Defensive-assignment (matchup) labels inferred from
the same tracking are not used: they are themselves model output, would add a layer of error,
and the question does not need them.




                                                16
S3.4   Rule predicates
Thresholds are the primary values fixed before registration, with the sensitivity values in
parentheses.
• P1, legal guarding position (Official Rules of the NBA 2015-16, Comments on the Rules
  II.A.2, p. 58; Rule 12B, Section II, p. 45; Comments II.C, p. 59). A defender who has reached
  a position first may keep it and may keep moving, provided that at the moment of contact
  he is not moving directly or obliquely toward the opponent. Predicate: the mean component
  of the defender’s velocity toward the offensive player over the 0.5 s before the window end
  is below 1 ft/s — a condition on direction with no cap on speed, because the text sets none,
  and the collision itself raises the defender’s speed inside the window (sensitivity: thresholds
  of 0.5 and 0 ft/s on the same component; and the project’s original definition, which added
  a cap of 3 ft/s on the mean speed over 0.5 s, together with a variant that caps the 0.3 s
  speed at 2 ft/s and ignores direction). The direction-only definition was adopted before
  registration, after a check against called block/charge decisions (Section S6.4). Not visible:
  whether both feet are on the floor, whether the defender faces the opponent, whether a
  limb is extended.
• P2, restricted area (Comments II.C, p. 60). A secondary defender inside the 4 ft arc
  cannot draw an offensive foul from a player driving directly to the basket, with an exception
  for a catch in the lower defensive box. Predicate: the defender’s centroid within 4 ft of
  the basket’s centre at tend ; this is the condition that R1 negates. The rule-versus-call
  comparison (Section S6.4) adds the condition that the offensive player’s path is direct (the
  component of his speed toward the basket at least 0.7 of the speed, a cone of about 45°;
  sensitivity 0.5 and 0.87, which leave the rule model’s agreement with the floor unchanged).
  The text’s secondary-defender condition and its lower-defensive-box exception were specified
  but are not approximated.
• P3, upward motion (Comments II.A.2, p. 58; II.C, pp. 59–60). Once an opponent has
  started his upward motion to shoot or pass, a defender may not move into his path, and
  an airborne player must be given room to land. Predicate: ball height rising over three
  consecutive frame-to-frame increments (four frames, 0.12 s at 25 Hz) while within 3 ft of the
  offensive player (sensitivity: ball above 8 ft and rising). Not visible: the jump itself. The
  window is short, and the ball rises after every dribble bounce within 3 ft of the ball handler:
  of the 1,958 review-scope segments on which the registered predicate is true, 57 % have the
  ball below 6 ft at the window end and 29 % at 8 ft or more, so the registered predicate reads
  the ball close to the offensive player and rising — a dribble rebound, a gather or the start
  of a shot — and the 8-ft variant the ball high and rising, the late phase of a shot or a pass;
  neither isolates the start of the upward motion that the rule protects. The score-adjusted
  tipping ratio of R3 is 0.89 [0.40, 1.72] under the registered predicate (Table 5 of the main
  text). A separate run of 300 resamples that compared the two predicates (seed 20261010)
  gives 0.89 [0.48, 1.85] for the registered predicate and 0.75 [0.27, 1.48] for the 8-ft variant
  (CC/INC inside 78/11 and 46/7), with no difference in either case.
• P4, off-path motion proxy for a legal screen (Rule 12B, Section III (4), pp. 45–46;


                                              17
   Comments II.A.3, p. 59). A screener who has established position may not move laterally
   or toward the opponent at contact, but may move in the same direction and path as
   the q
       opponent. Predicate: over the 0.3 s before contact, the screener’s off-path speed
   s=    ∥vs ∥2 − max(vs⊤ ud , 0)2 , with vs the screener’s mean velocity and ud the unit vector
   of the screened defender’s mean velocity over that time, is below 1.5 ft/s (sensitivity: total
   speed below 1.5 ft/s; non-along displacement below 1 ft over 0.5 s). P4 is thus the screener’s
   speed less its positive component along the screened defender’s direction of travel; it does
   not use the players’ relative position, closing speed or path — a screener closing from
   behind in the defender’s direction faster than the defender has s = 0 — so it is a proxy
   for off-path motion and not a ruling on the legality of a screen. An earlier version that
   used total speed would have judged the permitted same-direction movement illegal and
   was corrected against the text; it is kept as a sensitivity analysis, including a re-run of the
   registered configuration R2. Not visible: an extended leg or elbow.
• P4b, screen distance (Rule 12B, Section III (1), (3), pp. 45–46; Comments II.A.3, p. 59).
  Against a moving opponent the screener must leave room to stop or change direction, one to
   two normal steps depending on the opponent’s speed. Predicate: at the moment the screen
   is set, the screener–defender distance is at least k strides of 3 ft with k rising linearly from
  1 at rest to 2 at 15 ft/s (sensitivity: strides of 2.5 and 3.5 ft; k fixed at 1 or 2). Exploratory
   only, entering no registered configuration: it depends on the screen-set time of a candidate
   generator that misses many illegal screens (pitfall 5), and neither the stride length nor the
   interpolation is a number the text gives.
• P5, verticality (Comments II.A.2, p. 58). Not formalised: it requires jump height and
   arm position. It appears only as a text label.
• P6, block/charge composite. Charge if P1 holds and the contact is not one in which a
   defender in the restricted area (P2) meets a ball handler on a direct path to the basket;
   otherwise block. The text’s condition that the defender’s position predates the start of the
   upward motion (P3) is not implemented; like the secondary-defender condition and the
   lower-defensive-box exception (P2), it is not approximated. Its output is compared with
   the play-by-play’s charge and block types on called fouls (Section S6.4); the reports do not
   grade block/charge as a category.
   Elements of the text that depend on the effect of contact on the opponent — speed,
quickness, balance and rhythm (Rule 12B, Section I b(5), p. 44), freedom of movement, hand
contact, holding — are not formalised; they are visible only in the reviewers’ comments and
are used as strata there.

S3.5    The features by outcome
Table S9 summarises the features by whether the segment was called, on all segments except
those matched to take fouls (1,051,505), after the leakage fix of pitfall 7 (Section S4.7). Called
segments are closer, nearer the basket, far more often on-ball (67 % against 20 %) and in an
upward shooting motion (33 % against 7 %); the context features barely differ between the
two classes.



                                                18
            Table S9: Features by outcome of the segment. Continuous features: 10th /
            50th / 90th percentiles; indicators: share. All segments except take fouls (n =
            1,051,505); missing shares are of all segments.

  Feature                   Unit     Missing   Called: p10 / p50 / p90    Not called: p10 / p50 /
                                               (or share)                 p90 (or share)
  d_min                     ft       0         0.10 / 1.33 / 2.22         0.52 / 1.85 / 2.71
  closing_speed_pre         ft/s     1.5 %     0.84 / 2.75 / 6.35         0.72 / 2.65 / 6.98
  def_speed05               ft/s     1.2 %     2.39 / 6.46 / 12.43        1.77 / 5.24 / 11.15
  def_speed03               ft/s     1.5 %     2.18 / 6.34 / 12.35        1.65 / 5.23 / 11.21
  def_into_path             ft/s     1.1 %     −3.86 / 1.75 / 7.47        −2.26 / 1.79 / 6.87
  def_dist_hoop             ft       0         2.55 / 9.45 / 27.2         4.81 / 16.8 / 75.9
  def_in_paint              0/1      0         0.61                       0.39
  off_has_ball              0/1      0.2 %     0.67                       0.20
  off_speed_to_hoop         ft/s     1.9 %     −2.57 / 4.08 / 12.75       −3.48 / 1.51 / 10.26
  off_direct_path           0/1      1.9 %     0.53                       0.38
  b_z                       ft       0.2 %     1.76 / 4.96 / 10.57        1.55 / 3.89 / 10.61
  p3_upward                 0/1      0         0.33                       0.07
  screen_candidate          0/1      0         0.12                       0.30
  scr_non_along_            ft/s     0.4 %     0 / 0 / 0.66               0 / 0 / 3.89
  speed
  scr_moving                0/1      0         0.012                      0.029
  Segment duration          s        0         0.32 / 0.68 / 2.48         0.24 / 0.52 / 1.76
  clock_at_end              s        0         60.7 / 333 / 624           71.7 / 358 / 646
  shot_clock_filled         s        0         6.3 / 14.5 / 21.8          7.0 / 15.1 / 23.1
  score_margin_             points   0         −14 / −1 / 12              −13 / 0 / 12
  offense_start
  def_team_fouls            count    0         0/2/5                      0/2/5
  def_in_penalty            0/1      0         0.25                       0.23
  def_fouls_to_give         count    0         0/2/4                      0/2/4
  def_is_home               0/1      0         0.49                       0.50
  Overtime                  0/1      0         0.008                      0.008
  in_l2m_window             0/1      0         0.024                      0.018


S3.6    The sample of each analysis
Two counting units appear in the results (Table S10): the registered tests count listed records
of the reports, whereas the propensity, the bounds and the home-court example count segments
inside the review scope — 1,660 listed segments, 540 of them listed true fouls, after the
first-record rule for the 32 segments linked to two records, whose 14 excluded true-foul records
are a limitation checked and found immaterial (Section S10.2).


S4     The eight pitfalls in detail, and what generalises
Pairing an official review with sensor data invites a specific family of errors: the whistle that
produces the label also alters the sensor record, the reviewers write after they have decided,
and the engineered candidates for “a contact” embed the notions the reviewer applies. Each
coupling lets the assessment leak into a feature, a usability rule or a sampling frame, with
a spurious signal that an out-of-sample evaluation will confirm. In the terms of Kaufman
et al. (2012) this is leakage, information about the label that should not be available to the
model; Kapoor and Narayanan (2023) give a taxonomy of its forms in machine-learning-based

                                                  19
           Table S10: The sample used by each analysis. Records are listed plays of the
           reports with an assessment; the unit of the propensity analyses is the proximity
           segment. Game counts: 223 games are the intersection of Table 1 of the main
           text; 222 have a proximity segment inside the review scope; 221 have an analysed
           record with a prediction; 216 contain an INC or a CNC record and 189 a CC
           or an INC record. Five segments enter the main test as both a listed missed
           call and a listed correct non-call; they are among the 32 segments to which
           two records link, of which the segment-level analyses keep the record listed first
           (Section S10.2). The unlisted uncalled segments of the review scope number
           22,669; the selection comparison counts 22,667 because two lie in games without
           an analysed record.

    Analysis                       Unit             Sample
   Calling model (Section 5.1 of   segment, 631     1,051,505 segments after removing those matched
   the main text)                  games            to take fouls (21,358 called)
   Review-scope population         segment, 222     24,513 segments of the review scope (take fouls
   (Sections 5.1 and 5.4 of the    report games     excluded)
   main text)
   Main test and SA5               record           109 INC vs 1,101 CNC, 216 games
   SA1 (shooting and screen        record           45 INC vs 662 CNC, 198 games
   subset)
   SA2 (calling propensity,        record           445 CC vs 109 INC, 189 games
   discrimination)
   SA3, review budget              record           all 1,692 analysed records
   SA4 (configuration              record           109 INC and 1,101 CNC
   enrichment)
   N1 (text strata)                record           body contact 86 CC vs 12 INC; arm or hand 132
                                                    CC vs 30 INC
    N2, N3, N4                     record           109 vs 1,090; 92 vs 967; 32 vs 45
    Propensity slope, levels,      segment,         24,522 segments: the 24,513 review-scope
    tipping points, home-court     review scope     segments plus every segment linked to a
    example                                         confirmatory record, nine of which lie outside the
                                                    review scope by the segment’s own clock (eight in
                                                    the fourth period at 2:00.0–2:02.1, one at 2:32);
                                                    1,660 listed: 435 CC, 105 INC (540 listed true
                                                    fouls), 36 IC, 1,084 CNC
   Selection comparison            segment, 221     24,511 review-scope segments; 22,667 of the
   (Section S8)                    games            22,669 unlisted uncalled segments
   Registered follow-up (Section   segment, 631     1,051,505 segments: 18,824 close-late (507 called),
   5.7 of the main text;           games; screen    27,144 late-not-close; 308,011 screens with a
   Section S9)                                      computable predicate (661 called)



science. The eight pitfalls we encountered are summarised in Table S11 and described one by
one below; Section 7.3 of the main text states the lesson they share.




                                                   20
      Table S11: Pitfalls found in the review-plus-tracking design, with the measured
      magnitude and the remedy.

#   Mechanism            How it            Measured magnitude        Remedy
                         surfaced

1   Post-whistle         Blinded pilot,    Located 30 % of CC        Usability from
    frames are           pre-declared      vs 95 % of CNC;           pre-contact frames only;
    dead-ball or         rule;             lead-in-only rule 90 %    usability threshold 0.5
    absent, so a         exploratory       / 90 %. Whistle           balanced across
    “tracked on both     segment-          within 0.01 s of the      assessments; under the
    sides” usability     construction      last frame in a quarter   truncation check and the
    rule encodes the     check after       of called segments;       ablation (exploratory)
    call; in the last    the results       uncalled segments cut     the main test and the
    two minutes of the   were known        alike score 0.47 lower    level stable and the
    fourth period and                                                slope positive (0.44–0.53;
    of each overtime                                                 0.39, unchanged,
    period the clock                                                 without the duration
    also stops after                                                 alone; Section S4.1)
    every made
    basket, so the gap
    follows made
    baskets too. The
    same stop
    shortens called
    segments, whose
    boundaries,
    closest approach
    and duration are
    set on a run the
    call can cut
2   Whistle onset        Clock-stop        14 % of stops with an     Window ends at
    mostly               measurement       exact onset; estimated    min(closest approach,
    unobservable; the    on 25 games       onset a median            estimated onset);
    contact-to-last-                       0.25–0.33 s beyond the    sensitivity: window end
    frame gap is                           last running frame        at the last running
    decision-                                                        frame; calls with an
    dependent                                                        exact onset only
3   Review comments      Text-flag rates   “incidental” 30 %         Text never defines the
    written after the    by assessment     CNC vs 0.2 % INC;         sample; stratification
    decision                               body part named 45 %      within listed true fouls;
                                           CC vs 2.5 % CNC           validated extraction




                                             21
    #   Mechanism             How it          Measured magnitude        Remedy
                              surfaced

    4   Identity merges       Pilot;          ≈ 2.4 % of frames;        Merged frames =
        (two players at       prevalence      pair merged in 6.6 %      missing, never zero
        one coordinate)       around listed   CC / 7.5 % CNC /          distance; flagged
        concentrated in       plays           9.6 % INC; no             upstream
        close contact                         detectable association
                                              with the assessment
                                              (INC vs CNC OR 1.21,
                                              p = 0.49)
    5   Screen candidates     Recall on       ≈ 85 % of legal vs ≈      Candidates are features,
        require a slow        listed screen   55 % of illegal screens   never the sampling
        screener, so          plays by        recovered; on-ball        frame
        moving (illegal)      assessment      87 % vs off-ball 64 %
        screens are
        excluded by
        construction
    6   “First frame at       Pilot           4 of 50 pilot plays       Running-clock window [t
        the reported clock”   alignment       anchored in a dead        − 1 s, t + 2 s], anchor
        ambiguous when                        ball                      at closest approach;
        the clock is frozen                                             whistle from the
                                                                        clock-stop detector
    7   Centred             Coefficient       Offensive velocity        Causal kinematics; a
        smoothing or        check of the      missing 14.3 % of         test that deletes or
        central differences calling model     called vs 4.4 % of        scrambles post-window
        at the last         (play-by-play     uncalled segments; its    frames and fails if any
        pre-whistle frame   labels only),     missing indicator         feature changes
        read 1–3 frames     before            +0.52 per SD; after
        past the window     registration      the fix 2.3 % vs 1.9 %
        end, which are
        missing after a
        whistle
    8   A dead-ball hole    Gap and hole      Hole > 200 ms after       Window end moved 0.2
        right after the     distributions     the window end            s earlier for every play;
        window end: the     by call status    follows 7.2 % of called   plays with a hole
        last tracked frame, (systematic       vs 1.0 % of uncalled      excluded (both
        where the closest   64-game           segments                  registered sensitivity
        approach is read,   sample)                                     analyses)
        may precede the
        true contact


S4.1    Pitfall 1: post-whistle missingness encodes the call
Mechanism. After a whistle the clock stops and play is dead; the public release keeps moments
only around play-by-play events, so the frames after a called contact are typically absent,
whereas after an uncalled contact the tracking continues. Whether a contact’s follow-through


                                                22
is tracked is therefore a function of whether it was called. In the last two minutes of the fourth
period and of each overtime period the clock also stops after every made basket (National
Basketball Association, 2015, Rule 5, Section V(b)(2), p. 22), so in most of the review scope a
post-stop gap follows made baskets as well as whistles.
   Measured. In the blinded pilot (50 plays registered as excluded from every confirmatory
test; Section S12), the pre-declared rule for “the contact is located in tracking” required tracked
frames on both sides of the closest approach; after unblinding it had located 30 % of CC plays
but 95 % of CNC plays. The rule was a quality filter, not a feature, and it encoded the call. A
lead-in-only rule locates 90 % of both classes.
   Remedy. All usability and localisation rules use lead-in frames only, and the confirmatory
usability threshold — half of the 2 s before the play tracked — keeps the usable share balanced
across assessments (CC 88 %, CNC 87 %, IC 85 %, INC 89 %), whereas a threshold of 0.9 is
label-related (CC versus CNC odds ratio 0.77, p = 0.005).
   The same stop shortens the segment (exploratory, after the results were known).
The features read no frame after the window end, but the segment is delimited on the whole
approach: the detector uses running-clock frames only, so a called segment usually ends at
or near the whistle, whereas an uncalled segment runs on, and the closest approach, the
minimum distance and the duration are taken over a run that the call can shorten. Among
the called review-scope segments the whistle comes 0.72 / 1.00 / 1.51 / 2.44 / 4.10 s after
the segment’s start (10th to 90th percentiles); among all 22,015 called segments it comes
within 0.01 s of the segment’s last frame in a quarter and within 0.30 s in half, and the closest
approach precedes it by a median 0.92 s. A feature window is cut by the whistle (whistle
before the closest approach) in 0.0075 % of the uncalled segments and in none of the called
ones. This is an asymmetry of construction, not a read of frames after the whistle, and two
checks probe it. Truncation. Every uncalled review-scope segment is given a pseudo-whistle
drawn from that distribution and rebuilt from the pair’s running-clock frames up to it exactly
as the detector builds it, a segment with fewer than two inner frames disappearing; features
are recomputed by the production pipeline and scored by the stored fold models, in three
draws (Table S12). Recomputed unchanged from the frames, all 24,513 review-scope segments
of 222 games reproduce the stored out-of-fold scores (largest difference 2e-16). Cut the way
called segments are cut, uncalled segments look less like calls (their anchor moves earlier and
their run is shorter); the main test moves by at most 0.009, the level does not move, and the
slope rises, because missed fouls cut like calls sit lower on the score. The fold models are
those fitted on the original segments, so the check changes the evaluation data and not the
training data. Ablation. Refitted with the registered specification on the same folds without the
whole-segment features (Table S13), the calling model loses part of its discrimination without
the minimum distance and nothing without the duration, and no review-scope conclusion
depends on either; under both checks the slope stays positive: 0.48–0.53 with the uncalled
segments cut like called ones, 0.44–0.45 without the closest distance, and 0.39, unchanged,
without the duration alone; and they do not show that the asymmetry must lower the calling
model’s discrimination in general.



                                                23
             Table S12: Uncalled review-scope segments cut like called ones (exploratory):
             three draws of a pseudo-whistle from the called segments’ distribution. Segment-
             level counts of listed INC / CNC in brackets.

                                          Original        Draw 1       Draw 2        Draw 3
       Uncalled segments changed /       —                15.0 % /     15.3 % /      15.2 % /
       vanished                                           2.7 %        2.5 %         2.6 %
       Mean change of the calling        —                −0.47        −0.48         −0.49
       score, changed segments
       Calling-model AUC in the          0.793            0.807        0.807         0.807
       review scope (called vs
       uncalled)
       Segment-level INC-vs-CNC          0.468 (105       0.459 (102   0.467 (103    0.461 (102
       AUC                               / 1,075)         / 1,047)     / 1,056)      / 1,048)
       Propensity slope                  0.390            0.525        0.482         0.525
       Share of true fouls called at (0, 0.791            0.790        0.791         0.791
       1)

             Table S13: The calling model without the whole-segment features (exploratory),
             refitted with the registered specification on the same folds.

    Model                      Calling       Calling        Segment-        Slope      Share called
                               AUC, all      AUC,           level                      at (0, 1)
                               segments      review         INC-vs-CNC
                                             scope          AUC
    Registered                 0.841         0.793          0.468           0.390      0.791
    Without d_min and          0.802         0.755          0.467           0.450      0.795
    duration
    Without d_min              0.810         0.761          0.464           0.439      0.793
    Without duration           0.841         0.793          0.468           0.392      0.791


S4.2       Pitfall 2: the whistle is rarely visible
Mechanism. Features must stop at the whistle, because deceleration, the freezing clock and
the hand-off of the ball after a call are consequences of the decision. But the whistle itself is
seldom observable in the tracking stream. Only 14 % of clock stops have an exactly visible
onset; for the rest the onset has to be estimated as the last running-clock frame plus the clock
difference across the hole, and the estimated onset lies a median of 0.25–0.33 s beyond the last
tracked running frame, within 0.8 s for 90 % of stops.
   Remedy. The feature window ends at min(closest approach, estimated whistle onset), and
every feature reads only frames before that end; a unit test enforces the window end for all
features. Because the window ends at the closest approach when that comes first, and because
on called fouls the closest approach precedes the estimated whistle onset by 0.26 s, 0.93 s
and 2.73 s at the 10th, 50th and 90th percentiles, windows are almost never truncated by
the whistle: 0.0074 % of all segments, and none of the called ones. Two registered sensitivity
analyses vary the whistle time itself: the window end at the last running frame instead of
the estimated onset, and — for the calling propensity — only calls whose onset was observed
exactly.
   A remedy that turned out to be empty. The first version of the plan assumed a


                                                     24
second coupling: that called plays lose the last tenths of a second before the whistle to a
tracking hole, so that the interval between the contact and the last tracked frame would itself
be a proxy for the call, and it prescribed truncating the windows of non-called plays by the
empirical distribution of that interval on called plays. Measured on all segments, the interval is
0 ms at the 10th, 50th and 90th percentiles in both classes: the truncation would have changed
almost no window. The coupling that does exist is different and is pitfall 8 below. The episode
is recorded because a registered remedy for a mechanism that has not been measured is a
remedy for nothing.

S4.3    Pitfall 3: the review text depends on the assessment
Mechanism. The reviewers’ comments are written after the decision, and their vocabulary
differs by decision: “incidental” appears in 30 % of CNC comments and 0.2 % of INC comments,
and a body part is named in 45 % of CC comments but 2.5 % of CNC comments. The comment
describes the decision as much as the play.
   Consequence. A scope defined by text — “block/charge situations” by the reviewers’
phrases — would pull correct non-calls into the sample and leave missed calls out, and a
planned control comparing INC with CNC by contacted body part cannot be run, because
CNC comments almost never name a part. The same mechanism makes any text-derived play
type assessment-dependent: “screen” appears in 25.1 % of CNC and 21.2 % of INC comments
but 2.4 % of CC comments.
   Remedy. The confirmatory sample is defined by call type and tracking-derived usability
only; text flags stratify within an assessment class (CC against INC, in the negative control
N1 of Table S23), with the extraction validated against held-out human labels (Section S2.4).

S4.4    Pitfall 4: identity merges in the tracking stream
Mechanism. In roughly 2.4 % of frames, two different players carry identical (x, y) coordinates;
the merges come in runs of up to 3.6 s, are present in the raw release, and are concentrated
in close contact. A naive distance computation returns zero for such frames, manufacturing
“contact” exactly where the tracker lost the players.
   Is it label-related? Around the assessed plays of the intersection, the committing–
disadvantaged pair is merged at least once in the search window for 6.6 % of CC, 7.5 % of
CNC, 4.4 % of IC and 9.6 % of INC plays; loose-ball plays have the highest rate (13 %). A
logistic model of “pair merged” on assessment and play type with game-clustered standard
errors gives an INC-versus-CNC odds ratio of 1.21 (p = 0.49; CC versus CNC 0.82, p = 0.36).
Merge-induced missingness therefore shows no detectable association with the assessment; a
non-significant test does not show that the missingness is ignorable, and merged frames are
treated as missing.
   Remedy. Merged frames have no distance (never zero), do not start or end a segment, and
count as missing in every usability rule; the flag is produced upstream in the data-preparation
layer so that every downstream product sees the same frames as missing.



                                               25
S4.5    Pitfall 5: candidate generators exclude the violation
Mechanism. Event detectors are tuned on the typical, legal form of an action. A screen
candidate in the data-preparation layer requires the screener to be slow (speed below 6 ft/s
for at least 0.2 s). The illegal form of a screen — a moving screen — is defined by the screener
not being set. A detector built this way cannot see the violation that the audit flags.
    Measured. On the 342 usable assessed screen plays of the intersection, the candidate
matched the screener–defender pair within 1.5 s of their closest approach for 78 % of plays
(81 % at 3 s); recall was 87 % for on-ball screens but 64 % for off-ball screens. Split by
assessment, candidates recovered about 85 % of screens the league judged legal (CNC) but
about 55 % of those it judged illegal (CC and INC). Screener speed in the 0.5 s before contact
was higher on the misses (CNC 7.5 vs 3.9 ft/s), and plays on which the screener never stayed
below 6 ft/s for 0.2 s were recovered 53 % of the time against 87 % otherwise. Using the
candidates as the population of screen contacts would have under-sampled illegal screens and
biased P (D | x) for that play type in the direction of “screens are not called”. This is also why
the screen descriptives of the registered follow-up (Section S9.4), which use the candidates as
their frame, are reported as descriptions of the candidates only.
    Remedy. Candidates are features, never the sampling frame. Proximity segments come
from the pair-distance detector; screener-motion summaries from a matched candidate are
attached where one exists, and the screen predicates are computed from frames where none
does.

S4.6    Pitfall 6: anchor ambiguity at a frozen clock
Mechanism. The report gives the game clock at which a play occurred. The natural anchor
— the first tracking frame at which the clock reaches that value — is ambiguous whenever the
clock is frozen at that value: the first such frame may be the start of the freeze (a whistle,
that is, a called play) or its end (a restart after a dead ball). The ambiguity is not neutral,
because whether a freeze exists at the reported time depends on whether a whistle was blown.
In the pilot, 4 of the 50 plays anchored on the clock value landed in a dead ball.
    Remedy. Plays are searched among running-clock frames whose game clock lies in [t − 1
s, t + 2 s] around the reported time t, and the anchor is the closest approach of the named
pair within that window. The whistle time used for the window end comes from the clock-stop
detector, not from the report.

S4.7    Pitfall 7: centred smoothing reads past the window end
Mechanism. A centred smoothing filter or a central difference evaluated at the last pre-whistle
frame uses the next one to three frames, which exist for an uncalled contact and are often
missing after a whistle; a velocity read at the window end therefore fails more often on called
segments, and its missing-value indicator becomes a label proxy without any feature being
read after the whistle on purpose.
    Measured. In a coefficient check of the calling model, before registration and on play-
by-play labels only, the offensive player’s velocity toward the basket was missing for 14.3 %

                                               26
of called segments against 4.4 % of uncalled ones, and its missing indicator carried one of
the largest coefficients (+0.52 per standard deviation). The vectorised feature code used a
centred five-frame mean and central differences; a synthetic test against a causal reference
implementation had not seen the difference, because its synthetic trajectories had no holes.
   Remedy. Kinematics are now causal by construction, a test deletes or scrambles every
frame after the window end and fails if any feature changes, and everything was recomputed:
the missing shares became 2.3 % and 1.9 %, and the headline discrimination moved from 0.846
to 0.841 — the signal had not come from the leak, but the coefficient had.

S4.8    Pitfall 8: the closest approach can fall into a post-contact tracking
        hole
Mechanism. After a whistle the public feed often has a dead-ball gap. If that gap begins
immediately after the window end, the last tracked frame — the frame at which the closest
approach is measured — may precede the true contact, so that the observed “closest approach”
is an earlier, more distant configuration on called plays than on uncalled ones. This is the
mechanism that pitfall 2’s first version had guessed at, in its correct form: not a gap before
the whistle within the tracked frames, but a hole after the window end.
   Measured. A tracking hole longer than 200 ms immediately after the window end follows
7.2 % of called and 1.0 % of uncalled segments, measured on all segments except take fouls in
a systematic sample of 64 games — every tenth game of the 631 in identifier order, chosen
before any analysis.
   Remedy. The hole is a diagnostic (hole_after_ms) and never a feature. Two registered
sensitivity analyses address it: the window end is moved 0.2 s earlier for every play, called
or not, so that a hole cannot shorten one class selectively; and plays with such a hole are
excluded. The main test compares two classes of uncalled plays, which the mechanism touches
only through the 1.0 %; its main bearing is on the calling propensity (SA2, CC versus INC),
where the two classes differ in the hole rate.

S4.9    Two further remarks
Degenerate anchor features. A feature read exactly at the anchor can be degenerate by
construction. The closing speed of the pair evaluated at the closest approach is approximately
zero for every segment — the closest approach is where the distance stops decreasing — and
was replaced by the rate of approach over the 0.16–0.32 s before the window end.
   Recall differs by foul type in the expected direction (Section S3.1): the types with the lowest
recall, take and inbound fouls, are the geometry-free ones, which are excluded from the analysis
as take fouls or administrative types; their low recall is a reassurance about the detector rather
than a problem for the sample.

S4.10    Seven rules
The lessons of the eight pitfalls reduce to seven rules. (i) Decisions alter sensors: anything
computed from the record after the decision time — including quality filters, anchors and

                                                 27
localisation rules — is suspect. (ii) Auditors write after deciding: their narratives are outcome-
conditioned and cannot define a sample. (iii) Engineered candidates embed the rule they
detect: use physical events as the sampling frame and detectors as features. (iv) Sensor
failures cluster where the phenomenon is: test missingness for label dependence before treating
it as ignorable. (v) A constraint on what the features may read is enforced by a test that
alters the forbidden data, not by a convention in the code. (vi) A window that ends at a
decision-dependent moment leaks the decision through the frame at which features are read, so
window ends must be diagnosed by outcome class as carefully as window contents. (vii) None
of the eight pitfalls would have been visible in a cross-validated performance number; each
was found by a pre-declared check on non-confirmatory data or by a quality check of a model
that had seen no assessment, with the check written down before the answer was known, and
each remedy was recorded as a decision before the confirmatory sample was opened, except
the segment-shortening part of pitfall 1, found and checked after the results were known
(Section S4.1).


S5     Simulation details
S5.1    Settings, estimators and summaries
The generator of Section 4.7 of the main text is independent of the basketball code, so that
the generator and the estimators can be reused for any decision process with a selective review.
Each replication draws n = 20,000 units with covariates x, a true label Y ∼ Bernoulli(π(x)),
and a decision D with P (D = 1 | Y = 1, x) = e(x) and P (D = 1 | Y = 0, x) = f . A fifth of the
units lie in the review window; inside it every unit with D = 1 is listed, a unit with D = 0 and
Y = 1 is listed with probability κ, and a unit with D = 0 and Y = 0 is listed with probability
q(x), the material-non-call rule. A window shift δ moves the logit of the propensity between
the inside and the outside. Six simulation settings vary these ingredients, 100 replications
each, named here and lettered in Figure S2 and Table S14: constant propensity (A); varying
propensity, depending on x (B); shift, as B with δ ̸= 0 (C); incomplete listing, as B with
κ = 0.7 (D); false calls, as B with f = 0.03 (E); other selection, as B with a different non-foul
selection rule q(x) (F).
   Four estimators of π(x) are compared. The naive estimator treats every uncalled unit as
a non-foul, π̂ = p̂. The SCAR estimator divides p̂(x) by a single propensity estimated from
the listed units. The SAR estimator of Section 4 of the main text divides p̂(x), fitted on the
target population, by a propensity ê(x) estimated from the listed units that depends on x.
The bounds are the envelope of the SAR estimate over the grid f ∈ {0, 0.05}, κ ∈ {0.6, 1},
δ ∈ {−0.5, 0, 0.5}. Bias is the mean of π̂ − π over units and replications, inside and outside the
window; the pointwise error is the mean absolute error; coverage is the share of units whose
true π(x) lies inside the bounds.
   Five readings. (1) Treating non-calls as non-fouls is biased everywhere: the naive estimator
understates the prevalence of fouls by 0.07 to 0.10 in every setting. (2) A constant propensity
is right only when the propensity is constant: SCAR is unbiased in setting A, and under a


                                               28
                                                Table S14: Simulation results, 100 replications per setting, n = 20,000, window
                                                20 %. Bias = mean(π̂ − π).

     Setting             Naive bias,   Naive bias,   SCAR        SCAR         SAR bias,    SAR bias,    Bounds      Bounds        Bounds   SAR      SCAR
                         window        outside       bias,       bias,        window       outside      coverage,   coverage,     width,   MAE,     MAE,
                                                     window      outside                                window      outside       window   window   window
     A (SCAR)            −0.098        −0.083        −0.001      −0.000       −0.001       −0.000       0.991       0.993         0.233    0.018    0.019




29
     B (SAR)             −0.092        −0.091        −0.004      −0.019       0.004        0.006        0.966       0.973         0.255    0.022    0.066
     C (shift)           −0.066        −0.091        −0.001      −0.043       0.003        −0.032       0.960       0.973         0.192    0.019    0.050
     D (incomplete,      −0.092        −0.091        −0.029      −0.040       −0.025       −0.023       0.974       0.978         0.192    0.033    0.065
     κ = 0.7)
     E (false calls, f   −0.073        −0.070        0.023       0.009        0.040        0.049        0.966       0.976         0.289    0.043    0.056
     = 0.03)
     F (other CNC        −0.092        −0.091        −0.004      −0.019       0.004        0.006        0.966       0.973         0.255    0.022    0.066
     selection)
propensity that varies with x (B) its mean absolute error triples. (3) Given completeness,
the SAR estimator is unaffected by the selection of non-fouls: settings B and F differ only
in the material-non-call rule q(x), and every SAR figure is identical between them. (4) A
window shift biases only the out-of-window estimates (C: 0.003 inside, −0.032 outside); the
result holds only when p(x) is fitted on the target population — a first version that pooled the
calling model over all units was biased inside the window as well (−0.026, against 0.003 when
fitted on window units). (5) The two remaining violations behave as the algebra of Section 4
of the main text predicts: incomplete listing (D) understates π by 0.025, false calls at 3 % (E)
overstate it by 0.04.
    The bounds contain the true π(x) for 96–99 % of units in every setting — a share of units
whose true value lies inside the sensitivity bounds, not the repeated-sampling coverage of a
confidence interval — but they are wide, a mean width of 0.19 to 0.29 on the probability scale.
Their width is that of an identification set, which does not shrink with the sample size, and
the real data differ from the simulation in the number of segments, of verified true fouls and of
games alike, so the simulated width is no guide to the width on the real data; this is why we
report tipping points as the primary sensitivity summary and the envelope as a supplement
— a relative completeness ρ∗ for differences, a completeness gradient γ ∗ for slopes, and an
envelope for levels, because a uniform κ cannot reverse a difference at all.
    Full specification. Each setting draws n = 20,000 units in 100 replications with seeds
1000–1099. The covariates are x ∼ N (0, I3 ); a unit lies in the review window with probability
0.2, and inside the window x1 is shifted by +0.3. The prevalence is π(x) = σ(1.0 x1 −0.5 x2 −1.0)
and the calling propensity e(x) = σ(γ ⊤ x + c0 + δ · window), with false-call rate f . Inside
the window every call is listed; an uncalled foul is listed with probability κ and an uncalled
non-foul with q(x) = σ(η ⊤ x + q0 ); outside the window nothing is listed. The settings:

          Setting                  γ                c0    δ     κ     f      η             q0

          A, constant propensity   (0, 0, 0)        1.0   0     1     0      0             −1
          B, varying propensity    (1.0, 0, 0.5)    0.5   0     1     0      0             −1
          C, shift                 as B             0.5   0.5   1     0      0             −1
          D, incomplete listing    as B             0.5   0     0.7   0      0             −1
          E, false calls           as B             0.5   0     1     0.03   0             −1
          F, other selection       as B             0.5   0     1     0      (2.0, 0, 0)   −2

    Figure S2 gives the pointwise errors and the coverage of the bounds by setting.

S5.2    What the first simulation does not test
The generator takes x as given and correct, and takes the listing of missed fouls to be complete
or uniformly thinned. It says nothing about the case in which the features are poor proxies
for the physical contact — the case in which the rule model and the assessment disagree
because the centroid cannot see a foot or an arm — and nothing about a listing of missed
fouls proportional to the listing of non-fouls, or that varies with the calling score. The first
failure is not a failure of identification and no estimator repairs it; the second and third are
the subject of the calibrated simulation.

                                                   30
                                             naive      SCAR          SAR (this paper)




                                                                                             share of units inside the bounds
                                                                                                                                1.00
inside the audit window




                                                                                                 inside the audit window
                            0.10
   mean |π̂π̂ (x) − π(x)|




                                                                                                                                0.98
                            0.08

                            0.06                                                                                                0.96


                            0.04                                                                                                0.94

                            0.02
                                                                                                                                0.92

                                       A          B     C        D        E          F
                                                                                                                                        23     26     19     19     29     26
                                      scar       sar   shift incomplete false       cnc                                               0.     0.     0.     0.     0.     0.
                                                                                                                                     =      =      =      =      =      =
                                                                        calls    selection                                          w      w      w      w      w      w
                                                                                                                                  A      B      C      D      E      F




                                                                                             share of units inside the bounds
                            0.10                                                                                                1.00
outside the audit window




                                                                                                outside the audit window
                                                                                                                                0.99
   mean |π̂π̂ (x) − π(x)|




                            0.08

                                                                                                                                0.98
                            0.06

                                                                                                                                0.97
                            0.04

                                                                                                                                0.96
                            0.02

                                                                                                                                0.95
                                       A          B     C        D        E          F
                                                                                                                                        21     26     18     20     31     26
                                      scar       sar   shift incomplete false       cnc                                               0.     0.     0.     0.     0.     0.
                                                                                                                                     =      =      =      =      =      =
                                                                        calls    selection                                          w      w      w      w      w      w
                                                                                                                                  A      B      C      D      E      F
                                                                                                                                                 scenario
                                                                                                                                       (w = mean width of the bounds)


                                   Figure S2: Simulation study, 100 replications per setting, n = 20,000, review
                                   window 20 %. Rows: inside and outside the review window. Left: box plots over
                                   the replications of the mean absolute pointwise error |π̂(x) − π(x)| of the naive
                                   (uncalled = no foul), constant-propensity (SCAR, labels selected completely
                                   at random) and review-propensity (SAR, labels selected at random given x)
                                   estimators of the foul prevalence, by setting (A, constant propensity; B, varying
                                   propensity; C, as B with the propensity shifted by δ between inside and outside
                                   the window; D, as B with κ = 0.7; E, as B with f = 0.03; F, as B with another
                                   selection rule for non-fouls). Right: the share of units whose true prevalence
                                   lies inside the sensitivity bounds, with the mean width of the bounds (w) in the
                                   tick labels. The varying-propensity and other-selection settings (B and F) differ
                                   only in how non-fouls are selected for review and give identical SAR errors.


S5.3                           The calibrated simulation
The simulation of Section 4.7 of the main text is calibrated to the review scope in some
quantities and not in others (below): n = 24,500 units per replication, 200 replications per
setting. The calling score is drawn as z ∼ N (−4.0, 1.12 ), with z̄ = −4.0; fouling follows
π(z) = expit(−3.47 + (z − z̄)), a probability of 0.030 at the mean score and a marginal
prevalence of 4.94 % over the score distribution — so that geometry is informative about
fouling by construction; true fouls are called with e(z) = expit(1.32 + 0.39 (z − z̄)), a true slope
of 0.39 as estimated on the data; non-fouls are called with f = 0.002 in every setting. Listing
follows the review structure: every call is listed, an uncalled true foul is listed with probability
κ(z), and an uncalled non-foul with probability q(z) = expit(−3.3 + (z − z̄)). The four settings

                                                                                31
differ only in κ(z): base, κ = 1; completeness rising with the score, logit κ(z) = 0.85+0.5 (z − z̄),
which gives 0.70 at the mean score and 0.57 and 0.80 one standard deviation below and above
it; proportional selection at the scale 1/ max q, κ(z) = q(z)/ max q over the replication’s
units, so that missed fouls are listed by the same materiality gradient as non-fouls, scaled
so that the most call-like miss is listed with probability 1 (about 0.05 at the mean score);
and outside the grid, κ = 0.4 uniformly, below the registered grid’s lower end of 0.6. The
slope is a logistic regression of the call on z among the listed true fouls, with a 200-resample
percentile bootstrap interval. The share of true fouls called uses the registered estimator;
the “registered grid” column evaluates it at the four corners f ∈ {0, 0.05} × κ ∈ {0.6, 1}, and
the “feasible grid” column anchors the false calls on the listed calls as in Section S10.1 —
P (call, non-foul | z) = P (call | z) (1 − PPV(z)) m, with the positive predictive value from the
listed CC and IC — with the listed correct calls down-weighted in the propensity fit by the
expected share of rule false calls at their score, 1 − (m − 1)(1 − PPV)/PPV, at the corners
m ∈ {1, 2} × κ ∈ {0.6, 1}; no fixed f value is used, and on the real data the share is monotone
in m and κ, so the corners carry the extremes. The INC-versus-CNC AUC is the AUC of z
for listed uncalled true fouls against listed uncalled non-fouls. The calibration covers the size
(24,500 units against 24,513), the calling propensity (slope 0.39; about 0.79 at the mean score
and 0.843 averaged over true fouls), the false-call rate (0.002) and the prevalence at the mean
score; it does not cover the marginal prevalence (4.9 % against 3.1 % in the review scope),
the call rate (4.4 % against 2.6 %) or the listing slope of non-fouls (1.0 against 0.687 for all
uncalled segments). Table S15 gives the results; Section 4.7 of the main text summarises them.
   Under the base setting the main test’s AUC is 0.435 although geometry is informative
about fouling by construction: the listed non-calls on both sides are selected toward call-like
segments, and the two selected sets are not separated by the score that selected them. Under
the proportional-selection setting the identification of the propensity fails and no envelope
covers the truth; under rising completeness the slope is biased toward zero and its interval
covers the truth in 77 % of replications; when the truth lies outside the registered grid (κ = 0.4)
the share called is overstated by 0.086. The point-only feasible envelope covers the truth
in 56 % of replications even in the base setting — its upper end is the point estimate at
(m, κ) = (1, 1), on average 0.840 against a truth of 0.843 — which is why envelopes are reported
with the union of their intervals.
   The benchmark of the main test. A third run, exploratory, keeps the generator of
the base and proportional-selection settings and varies the slope of the foul prevalence on the
calling score from 1.0, the base value, down to 0, at which the score carries no information
about fouling, and up to 1.5; n = 24,500, 300 replications per arm, calling propensity slope
0.39 (Table S16). Under complete listing of misses the value of an uninformative score is 0.17,
far below one half, and the registered rule, symmetric about one half, labels it “informative”
in every replication — one sign that one half is not a universal value for no information —
while every arm with a slope of at least 1.0 lands in the “insufficient” zone; under proportional
selection of misses the uninformative value is 0.41, inside that zone, and the rule labels an
informative score “informative” only at a slope of 1.5. The zones are drawn with the observed
half-width of 0.055, held fixed rather than re-estimated, so the shares describe the rule’s


                                                 32
                                     Table S15: Simulation calibrated to the review scope (exploratory, not regis-
                                     tered): n = 24,500, 200 replications, true slope of logit e on the calling score
                                     0.39, geometry informative about fouling. Coverage is the share of replications
                                     whose interval or envelope contains the truth; the feasible grid is the false-call
                                     range of Section S10.1, with the correct calls down-weighted as in Section S10.1.

     Setting                       Listed true   Slope (bias)   Slope CI    Share called:      Coverage,         Coverage,       INC-vs-CNC
                                   fouls                        coverage    truth / estimate   registered        feasible        AUC (5–95 %)
                                                                            at (0, 1)          envelope          envelope




33
                                                                                               (width)           (width)
     Base: complete listing,       1,212         0.396          0.93        0.843 / 0.840      1.00 (0.128)       0.56 (0.088)   0.435
     selection of non-fouls only                 (+0.006)                                                                        (0.399–0.471)
     Completeness rising with      1,162         0.283          0.77        0.843 / 0.874      1.00 (0.095)       1.00 (0.074)   0.470
     the score                                   (−0.107)                                                                        (0.426–0.513)
     Same selection for missed     1,045         −0.417         0.03        0.843 / 0.977      0.00 (0.029)       0.00 (0.017)   0.671
     fouls and non-fouls                         (−0.807)                                                                        (0.582–0.752)
     Truth outside the             1,097         0.399          0.94        0.843 / 0.929      0.00 (0.064)       0.00 (0.046)   0.433
     registered grid                             (+0.009)                                                                        (0.372–0.489)
classification at that width, not the power or type-I error of the full analysis; the replication
spread in the proportional-selection arms is about three times wider; and the arms are not
calibrated to the relation between the score and the calls in the data, whose data-calibrated
counterpart is Table S30 (Section S8.3).

             Table S16: The main-test analogue as the calling score becomes uninformative
             about fouling (synthetic, exploratory): n = 24,500, 300 replications per arm,
             calling propensity slope 0.39; each replication zoned by its own AUC ± the
             observed half-width 0.055. Slope 0 means the score carries no information about
             fouling; slope 1.0 is the base setting of Table S15.

  Listing of missed       Slope of the    INC-vs-CNC AUC,       Share “in-    Share       Share
  fouls                   foul            mean (5–95 %)         sufficient”   “informa-   “inconclu-
                          prevalence                                          tive”       sive”
                          on the score
  Complete listing of     0.0             0.174 (0.146–0.206)   0.00          1.00        0.00
  misses
  Complete listing of     0.25            0.229 (0.195–0.261)   0.00          1.00        0.00
  misses
  Complete listing of     0.5             0.289 (0.251–0.326)   0.00          0.59        0.41
  misses
  Complete listing of     1.0             0.434 (0.391–0.481)   0.83          0.00        0.17
  misses
  Complete listing of     1.5             0.579 (0.534–0.628)   0.70          0.00        0.30
  misses
  Same selection for      0.0             0.410 (0.264–0.568)   0.46          0.11        0.43
  misses
  Same selection for      0.25            0.476 (0.333–0.635)   0.65          0.03        0.32
  misses
  Same selection for      0.5             0.546 (0.374–0.705)   0.61          0.06        0.33
  misses
  Same selection for      1.0             0.676 (0.554–0.782)   0.11          0.32        0.56
  misses
  Same selection for      1.5             0.779 (0.683–0.858)   0.01          0.89        0.10
  misses




S6     The calling model: regions, calibration, and the rule model
       against the floor
Table 3 of the main text gives the model’s out-of-sample discrimination: geometry carries
essentially all of it, inside the review scope the full model separates called from uncalled
segments at 0.793 and among contested on-ball drives at 0.622, and the gradient-boosting
model of SA5 reaches 0.854 and 0.674; both are close to calibration on play-by-play calls over
the range that holds almost all segments, the logistic model over-predicting in the highest bin
of the review scope (Section S6.3). The follow-up of Section S9 gives a targeted estimate for the
close-late indicator. The model describes where officials call, not where fouls occur: no player
or official effects are in it, by design, and its coefficients are associations given two-dimensional
centroids.
   The rulebook’s own conditions, computed from centroids, agree only weakly with the floor

                                                   34
— on called block/charge decisions the direction-only predicate for legal guarding position
agrees with the call type in 55.7 % of 1,376 segments, a chance-corrected agreement of 0.14,
and no definition raises it above 0.16 — with the proviso that practice departing from the text
and the proxy failing cannot be told apart (Section S6.4).

S6.1    What the model has learned: coefficients and partial dependence
The model is readable (Table S17). The strongest effects are possession, the closest centroid
distance and the defender’s distance to the basket; the two defender speeds are collinear and
are read together — a defender who moved fast over the last half second but slowed in the last
three tenths is the most likely to draw a call; the negative coefficients on closing speed and on
the defender’s velocity toward the opponent are conditional on the closest distance and are
not statements about legality; and at equal geometry, segments that coincide with a screen
candidate are called less often. Every context feature has |β| < 0.07 per standard deviation.

             Table S17: Largest coefficients of the calling model (mean over the five fold
             models; the range across folds is narrow, 0.70 to 0.71 for the largest).

   Feature                           β per SD          OR per SD    In natural units
   Offensive player has the ball     +0.70             2.02         OR 5.6, ball vs no ball
   Closest centroid distance         −0.57             0.56         OR 0.48 per ft
   Defender’s distance to the        −0.51             0.60         OR 0.98 per ft
   basket
   Defender’s speed, last 0.5 s      +0.28             1.32         OR 1.08 per ft/s (read jointly
                                                                    with the 0.3 s speed)
   Matched screen candidate          −0.24             0.79         OR 0.59
   Defender’s speed, last 0.3 s      −0.12             0.89         collinear with the 0.5 s speed
   Closing speed before contact      −0.11             0.90         OR 0.96 per ft/s
   Ball height                       +0.10             1.10
   Offensive player’s speed          +0.10             1.10         OR 1.02 per ft/s
   toward the basket
   Upward shooting motion            +0.08             1.08         OR 1.33
   (proxy)
   Defender’s velocity toward the    −0.06             0.94         OR 0.985 per ft/s
   opponent
   Missing-value indicators          −0.06 to −0.18                 none large after the fix of
                                                                    pitfall 7 (Section S4.7)


    Figure S3 gives the partial dependence of the calling probability on six geometric features:
the mean out-of-fold calling probability falls from 0.039 at 0.5 ft to 0.009 at 2.75 ft of closest
distance, the 10th and 90th percentiles of the data, and from 0.027 at 5 ft to 0.016 at 30 ft of
the defender’s distance to the basket; the remaining four move it by a few thousandths over
their central ranges.

S6.2    Readable regions
A depth-three surrogate tree fitted to the out-of-fold predictions of the calling model on the
raw features, on a random sample of 300,000 segments, reproduces them with R2 = 0.75 and
gives the model’s behaviour in eight regions (Table S18); the regions’ shares and observed call


                                                  35
                    Call model, partial dependence: pooled over the five folds, each fold model on its own evaluation fold
                                       (thin lines: single folds; shaded: 10th–90th percentile of the data)
                 0.04
mean P(called)




                 0.03


                 0.02


                 0.01


                        0.5      1.0   1.5         2.0         2.5     3.0       −2.5   0.0    2.5        5.0   7.5 0.0      2.5       5.0   7.5   10.0
                                  closest distance (ft)                          closing speed before contact               defender speed, last 0.3 s
                                                                                             (ft/s)                                   (ft/s)

                 0.04
mean P(called)




                 0.03


                 0.02


                 0.01


                          −5.0     −2.5      0.0         2.5         5.0     0           10          20           30   −5          0         5       10
                        defender velocity toward opponent                        defender distance to hoop (ft)           offence speed toward hoop
                                       (ft/s)                                                                                        (ft/s)


                              Figure S3: Partial dependence of the calling probability on six geometric
                              features. Each panel sets one feature to the value on the horizontal axis while
                              the other features keep their observed values, and plots the mean out-of-fold
                              P(called), pooled over the five cross-fitting folds with each fold model evaluated
                              on 4,000 segments of its own evaluation fold (thick line pooled, thin lines the
                              five folds); the shaded band marks the 10th to 90th percentile of the feature in
                              the data and the dotted line its median. The vertical scale is the same in all
                              panels. Labels are play-by-play calls; no league assessment is used.


rates refer to that sample. In the region where calls concentrate — the offensive player has
the ball, the centroids come within about 1 ft, and the defender is within roughly 18 ft of
the basket — the model’s mean probability is 0.17 and the observed call rate 0.14; the region
holds 2.9 % of all segments. Off-ball segments at more than about 2 ft, 40 % of all segments,
are called three times in a thousand.

S6.3                     Calibration
The version of the calling model computed with the leaking kinematics of pitfall 7 (Section S4.7)
gave 0.846, 0.789 and 0.613 on all segments, the close-late window and the contested on-ball
drives, against 0.841, 0.780 and 0.622 after the fix, so closing the leak moved the headline
figure by half a point and the contested-drive figure in the other direction.

S6.4                     The rule model against the floor: block/charge (exploratory)
The same contact is judged three times: by the on-floor official (D, summarised by p), by
the league (YL , available inside W ), and by the rulebook, whose conditions are written as


                                                                                          36
                                              Table S18: Readable regions of the calling model: depth-three surrogate tree on
                                              raw features, fitted on a random sample of 300,000 segments (fidelity R2 = 0.75).
                                              Shares are of that sample; p̄ is the model’s mean out-of-fold probability in the
                                              region; “observed” is the region’s play-by-play call rate; the eight regions are
                                              the tree’s leaves and cover the whole sample.

                                    Region                                                                                               Share of segments           p̄      Observed
                                    With the ball, closest distance ≤ 1.1 ft, defender ≤ 18                                              2.9 %                       0.17    0.14
                                    ft from the basket
                                    With the ball, closest distance > 1.1 ft, defender ≤ 17                                              7.2 %                       0.07    0.09
                                    ft
                                    With the ball, closest distance ≤ 1.1 ft, defender > 18                                              2.0 %                       0.06    0.05
                                    ft
                                    Without the ball, closest distance ≤ 0.9 ft, defender ≤                                              4.9 %                       0.03    0.03
                                    13 ft
                                    With the ball, closest distance > 1.1 ft, defender > 17 ft                                           8.8 %                       0.03    0.03
                                    Without the ball, closest distance ≤ 0.9 ft, defender >                                              6.4 %                       0.013   0.018
                                    13 ft
                                    Without the ball, closest distance 0.9–1.85 ft                                                       28.1 %                      0.009   0.009
                                    Without the ball, closest distance > 1.85 ft                                                         39.7 %                      0.005   0.003




                                                                                                                                                    review scope (n = 24,513;
                                                    all segments (n = 1,051,505)                                                                      ten equal-count bins)

                                                  logistic (main)                                                                 0.14           logistic (main)
observed call rate (play-by-play)




                                                                                              observed call rate (play-by-play)




                                    0.150         gradient boosting                                                                              gradient boosting
                                                                                                                                  0.12
                                    0.125
                                                                                                                                  0.10

                                    0.100
                                                                                                                                  0.08

                                    0.075
                                                                                                                                  0.06

                                    0.050                                                                                         0.04

                                    0.025                                                                                         0.02

                                    0.000                                                                                         0.00

                                            0.000 0.025 0.050 0.075 0.100 0.125 0.150 0.175                                              0.00 0.02 0.04 0.06 0.08 0.10 0.12 0.14
                                                 mean predicted P(called), out-of-fold                                                       mean predicted P(called), out-of-fold


                                              Figure S4: Calibration of the two calling models on play-by-play calls, out of
                                              fold: observed call rate against mean predicted probability in equal-count bins
                                              — twenty bins for all proximity segments (left), ten for the 24,513 segments of
                                              the review scope (right); the dotted line is the identity. Both models are close
                                              to the line over the range that holds almost all segments; the logistic model
                                              over-predicts in the highest bin of the review scope (0.134 predicted, 0.113
                                              observed), the boosting model does not (0.142, 0.139).




                                                                                         37
predicates on tracking data (Section S3.4). We treat the pairwise disagreements as objects
of study, with one proviso attached to every rule-based result: when the rule model and
either judge disagree, the disagreement can mean that practice departs from the text or that
a two-dimensional proxy for the text has failed, and the two are not separable with these
data. The block/charge decision is where the rulebook’s conditions are most explicit. The
comparison here is between the rule predicates of Section S3.4 and the on-floor call type on
segments that were called; it uses no league assessment, it was not registered as confirmatory,
and it is reported as exploratory.
   Population and rule model. Among the segments of all 631 games, 1,376 are matched
to a called charge or a called block; officials called a charge in 41.6 % of them. The rule model
(P6) declares a charge when the defender had a legal guarding position (P1) and the contact
is not one in which a defender in the restricted area meets a ball handler on a direct path
to the basket; three conditions of the text — that the defender’s position predates the start
of the upward motion, that the restricted-area rule applies to a secondary defender, and the
lower-defensive-box exception — are not approximated. Everything therefore turns on P1, and
this comparison is what settled its definition. The project’s original predicate capped both
the defender’s speed and his velocity toward the opponent; the text caps only the direction.
Table S19 reports the direction-only predicate that is now primary, its two threshold variants,
and the original speed-capped predicate with its own variant, which remain as sensitivity
analyses — including, for the registered risk configurations R1 and R3 that use P1, a re-run
under the original definition (Table S21). The decision was made before registration, on the
basis of this table alone.
   Reading. Agreement between the written conditions, as we can compute them, and the
on-floor call is weak under every definition: Cohen’s kappa never exceeds 0.16. The two
families of definition fail in opposite ways. With the original speed cap the rule model declares
a charge on 6.5 % of these segments against the officials’ 41.6 %, because defenders on called
charges are not slow — their median speed over the 0.5 s before contact is 5.4 ft/s (7.8 ft/s
on called blocks) — but move away from the ball handler: median velocity toward him −1.4
ft/s, against +0.1 ft/s on called blocks. The text supports the direction reading: a defender
who has established position may keep moving, provided he is not moving directly or obliquely
toward the opponent at contact, and the text sets no speed cap (Official Rules of the NBA
2015-16, Comments on the Rules II.A.2, p. 58). With the direction-only definition the rule
model declares a charge about as often as the officials do (51–60 % against 41.6 %), but the
agreement stays weak; a predicate that contradicts the text and declares almost every called
charge illegal cannot serve as the rulebook’s voice, which is why the direction-only predicate
became primary. The share of the offensive player’s speed that must point at the basket is
immaterial: at 0.5, 0.7 and 0.87 the kappa is 0.142, 0.144 and 0.142. Inside the review scope
there are only 29 such segments (10 called charges; agreement 0.448, kappa −0.115), too few
to relate this to the league’s assessments.
   What this can and cannot mean. Two explanations remain and the data cannot
separate them: enforcement departs from the text, or the proxy fails — a two-dimensional
centroid cannot see whether the feet were set, where the torso was, or the timing of the contact


                                               38
           Table S19: Agreement between the rule model’s verdict and the on-floor
           call type on 1,376 called block/charge segments, by the definition of P1 (legal
           guarding position). “Agreement” is the share of segments on which the rule
           verdict equals the play-by-play call type; the last two columns give the rule’s
           verdicts (charge / block) among the floor’s charges and among the floor’s blocks.

         P1 definition           Agreement     Cohen’s    Rule        Floor        Floor
                                               kappa      says        charge:      block:
                                                          “charge”    rule         rule
                                                                      charge /     charge /
                                                                      block        block
         Primary: direction      0.557         0.14        60.0 %     394 / 178    431 / 373
         only — velocity
         toward the
         opponent over 0.5
         s < 1 ft/s
         Direction only, < 0.5   0.569         0.16        56.5 %
         ft/s
         Direction only, < 0     0.578         0.16        51.2 %
         ft/s
         Original definition,    0.611         0.09        6.5 %      63 / 509     26 / 778
         sensitivity: as
         primary, plus mean
         speed over 0.5 s < 3
         ft/s
         Speed only,             0.599         0.05        4.0 %
         sensitivity: mean
         speed over 0.3 s < 2
         ft/s, direction
         ignored (n = 1,368)


relative to the shooter’s upward motion. The comparison is therefore reported as a description
of the gap between the computable text and the floor, not as evidence about officials; three
conditions of the block/charge text — that the defender’s position predates the start of the
upward motion, the secondary-defender condition and the lower-defensive-box exception — are
not approximated. Its use is that it fixed the definition of P1 that enters the registered risk
configurations. The three pairwise comparisons of the three adjudicators are all on the table
once the registered results are in: rule against floor, here; league assessment against rule, the
enrichment test SA4 (no enrichment of listed missed fouls in any rule-defined configuration);
and floor against league assessment, the composition of the analysed records together with
SA2.


S7     The registered analyses: additional tables and figures
S7.1    What was known before registration, the registered specification, and
        the analyses at a glance
The registered specification of the bounds and tipping points. The propensity is
estimated as a function of one variable, z = logit p̂(x), the out-of-fold calling probability of
Section 5.1 of the main text on the logit scale: logit e = a + bz, fitted on the listed true fouls

                                                  39
with INC weighted by 1/κ, since 540 listed true fouls do not support a propensity with many
features. The calling probability that enters π is the recalibration of p̂ on the review-scope
units, PW (D | z), and π(z) = (PW (D | z) − f )/(e(z) − f ), clipped to [0, 1]; the units are every
proximity segment inside the review scope, take fouls excluded — 24,513 segments in 222 games
— together with 9 confirmatory segments that the 2 s linking window brings in from outside
the scope — eight in the fourth period at 2:00.0–2:02.1 and one at 2:32. Reweighting every
INC by 1/κ multiplies the CC-to-INC odds of both groups of a configuration by κ, and the
ordering of two shares is the ordering of their odds, so the sign of a difference is invariant to a
uniform κ and no tipping κ for a difference exists; the relative completeness ρ∗ is reported with
a game-clustered bootstrap interval and reads as the factor by which the reviewers would have
to list missed calls inside the configuration more completely than outside it for the observed
difference to be an artefact of the listing. The completeness gradient γ ∗ = −b is exact for the
population logistic model and reproduced closely by the weighted refit. The two levels are
reported at (f, κ) = (0, 1) with a game-clustered bootstrap interval and as an envelope over the
registered grids, and the exploratory feasible-f envelope (Section S10.1) adds the union of the
intervals over the grid so that sampling error is not left out. Every interval is a game-cluster
bootstrap: 500 resamples for e(z), the levels and the home-court coefficient, 300 for ρ∗ . The
calling score is held fixed in the resamples (Section 5.2 of the main text). A game-cluster
bootstrap that refits the first-stage model in every resample (B = 200; the same folds and the
registered penalty) gives 0.238–0.530 for the propensity slope against 0.238–0.537 with the
score held fixed in the same resamples, and 2.26–6.71 against 2.26–6.80 for the cancelling ratio
(standard-deviation ratio 0.97–0.99), so for these quantities holding the score fixed does not
understate the uncertainty; the main test’s AUC and the contrasts were not refitted with the
first stage and stay conditional on it. A resample lacking either class among the listed true
fouls would be skipped; a resample holds on average 105 listed missed calls (70–142) and 437
correct calls (341–523), and none of 1,000 lacked either class.
    The plan was written after the pilot (Section S12) and before any relation between a
tracking feature and a league assessment had been computed on non-pilot plays. It was not
written blind to the data, and the registered document discloses what had been seen before
registration: the 50 pilot plays, excluded from every registered analysis; descriptive counts of
the report table by assessment and play type, including the comment-word rates of pitfall 3
(Section S4.3); the calling model of Section 5.1 of the main text, fitted with play-by-play labels
on all segments, whose out-of-fold discrimination of calls on play-by-play labels was known
and disclosed in the registration (0.841 on all segments and 0.793 inside the review scope;
gradient boosting 0.866 and 0.854) and which had never been evaluated against an assessment;
the comparison of the rule predicates with called block/charge decisions (Section S6.4); and
one run of the confirmatory script on data with the assessments randomly permuted, which
returned an AUC of 0.49 [0.44, 0.54] and the zone “insufficient”. Several parts of the plan
were adjusted on the basis of this prior work before registration — the causal-kinematics fix of
pitfall 7, the take-foul exclusion, the direction-only definition of legal guarding position, the
whistle-time sensitivity analyses, the addition of SA5, the bounds specification and its units,
and the review-budget analysis — and the adjustments are part of the registered plan, not


                                                40
deviations from it. A template for registering analyses of existing data builds on the same
kind of disclosure (van den Akker et al., 2021).

             Table S20: Registered analyses at a glance. SA1–SA5 are the secondary
             analyses S1–S5 of the registered plan, renamed in the paper so that the label
             does not collide with this supplement’s section numbers. The gradient-boosting
             score of SA5 has hyperparameters fixed in advance and not tuned: learning
             rate 0.1, at most 400 iterations, 31 leaf nodes, at least 200 samples per leaf,
             L2 regularisation 1.0, early stopping on 10 % of each training fold after 20
             iterations without improvement, random seed 9; the logistic penalty is chosen
             among C ∈ {0.01, 0.1, 1, 10} by inner five-fold cross-validation

  Analysis           Sample               Statistic                            Criterion or expectation
  Main               INC 109 vs CNC       AUC of the out-of-fold calling       symmetric three-zone
                     1,104 (at most 3     probability; game-clustered          rule at 0.65 / 0.35
                     fewer after the      bootstrap CI (2,000 resamples)
                     take-foul
                     exclusion)
  SA1                shooting + screen    same                                 reported; text-defined
                     subset                                                    caveat
  SA2                CC 453 vs INC        AUC                                  reported
                     109 (445 CC after
                     the take-foul
                     exclusion)
  SA3                all analysed         should-call share against p̂(x)      reported, conditional on
                     records              in equal-count bins                  review
  SA4                INC vs CNC in        Fisher’s exact, Holm                 enrichment
                     R1–R3
  SA5                INC vs CNC           AUC of the gradient-boosting         reported alone; main
                                          score; same CI and rule              test governs if they
                                                                               disagree
  Home-court         CC vs INC, listed    c in logit e = a + bz + cH, H        reported with a
  example            true fouls           = committing player’s team at        500-resample
                                          home                                 game-cluster interval; no
                                                                               confirmatory claim
  N1–N4              as defined           AUC / interval                       body > arm; ≈ 0.5;
                                                                               below main; ≈ 0.5
  Review             analysed records     errors (IC or INC) among the         curve and k = 50 / 100 /
  budget                                  first k reviews:                     200; descriptive, no test
                                          disagreement-score order; by
                                          type (other-fold cell error
                                          rates, random ties, seed 9);
                                          random (1,000 orders, mean
                                          and 5–95 % band)
  Sensitivity        as defined; bounds   same statistics; ρ∗ , γ ∗ , (f, κ)   Section 4.3 of the main
                     on the               envelopes, δ                         text
                     review-scope units


   The registered sensitivity variants vary, one at a time, each choice identified as consequential
before registration: usability thresholds of 0.75 and 0.9 on pre-play coverage; linkage, by inverse-
probability weights for “usable and linked” by assessment and play type, and the sensitivity
sample with forced features; segment thresholds of 2.5/3.5 ft; rule-predicate alternatives, with
R1 and R3 recomputed under the original speed-capped P1 and R2 under a plain screener-speed
rule; whistle time, with the window end at the last running frame, only calls with an exactly

                                                      41
observed onset, every window end moved 0.2 s earlier with the window length preserved and
the closest distance re-read, and plays with a post-window hole longer than 200 ms excluded;
the 5 Hz features (Section S3.2); temporal transport, with models trained on games before
2016-01-04 and evaluated after; and the non-identified parameters on the grids of Section 4.3
of the main text.

S7.2                                         SA3: the should-call share against the calling score


                                                SA3: should-call share against the calling score, listed plays
 share assessed as should-call (CC + INC)




                                            0.40


                                            0.35


                                            0.30


                                            0.25


                                            0.20


                                            0.15
                                                   0.00         0.05   0.10      0.15     0.20                            0.25
                                                                    mean out-of-fold P(called)

                                               Figure S5: SA3: the share of listed plays assessed as should-call (CC and INC
                                               against IC and CNC) against the mean out-of-fold calling probability in ten
                                               equal-count bins of the 1,692 analysed records. The curve is conditional on the
                                               play having been listed; no identity line is drawn, because the should-call share
                                               among listed plays is not the quantity the model estimates, and the figure shows
                                               an association that levels off rather than a calibration.

                       The should-call share rises from about 0.2 in the lowest bins to about 0.4 by the middle
of the range — 0.229, 0.160, 0.296, 0.349 and 0.373 over the first five bins, at mean calling
probabilities from 0.004 to 0.031 — and is flat at 0.33–0.41 over the upper half.




                                                                                      42
S7.3    SA4 with the registered sensitivity rows

           Table S21: SA4: enrichment of INC relative to CNC in the registered risk
           configurations (Fisher’s exact test; Holm within SA4), with the registered
           sensitivity rows.

         Configuration            INC in /   CNC in /     Odds ratio   p       p (Holm)
                                  out        out
         R1: drive, no legal      6 / 103    84 / 1,017   0.71         0.565   1.000
         guarding position,
         outside the restricted
         area
         R2: screen contact,      29 / 80    230 / 871    1.37         0.178   0.534
         screener moving off
         the defender’s path
         R3: ball close to the    11 / 98    136 / 965    0.80         0.644   1.000
         offensive player and
         rising, no legal
         guarding position
         (registered as “upward
         motion”)
         R1, sensitivity:         16 / 93    186 / 915    0.85         0.686   not
         speed-capped P1                                                       adjusted
         (original definition)
         R2, sensitivity:         33 / 76    291 / 810    1.21         0.427   not
         plain-speed P4                                                        adjusted
         R3, sensitivity:         17 / 92    221 / 880    0.74         0.312   not
         speed-capped P1                                                       adjusted
         (original definition)


   Fisher’s test and Holm’s correction treat the records as independent, whereas records of
one game may be correlated. A game-clustered check (exploratory; odds ratio with 0.5 added
to each cell, 1,000 game-cluster resamples and 1,000 within-game permutations) gives 0.76
[0.26, 1.42] for R1, 1.39 [0.90, 2.10] for R2 and 0.83 [0.39, 1.37] for R3, with within-game
permutation p of 0.49, 0.19 and 0.53. None is significant, as with the registered tests.

S7.4    The home-court example
The home-court example was registered as an illustration of the tipping-point machinery and
not as a test: logit e = a + bz + cH on the listed true fouls, with H the indicator that the
fouling player’s team is at home and a minimal detectable difference of about ten percentage
points stated in advance (Table S22). The interval of c, almost one logit unit wide, rules out
neither a modest advantage nor a modest disadvantage; being built from true fouls alone, the
example is a comparison of the kind that Section 4.4 of the main text classes as unaffected by
the selection of non-calls.

S7.5    The AUC-type analyses and the negative controls
All secondary analyses are reported whatever the main test shows, with Holm’s correction
within SA4. SA1 applies the main statistic to the shooting-foul and screen subsets pooled


                                              43
          Table S22: The home-court example on the 540 listed true fouls (registered;
          no confirmatory claim). The registered relative completeness is given for com-
          pleteness of reporting; a tipping ratio for a difference that is itself null is not
          meaningful, and the coefficient alone is reported.

     Quantity                                                              Value
     CC share among true fouls, fouling team at home (n = 271)             0.801
     CC share among true fouls, fouling team away (n = 269)                0.810
     Coefficient c on logit e at equal calling score [95 % CI]             −0.061 [−0.514, 0.431]
     Registered ρ∗ = exp(−c) [95 % CI]                                     1.06 [0.65, 1.67]


(“screen” comes from the comment text, which is why SA1 is secondary); SA2 is the AUC
of the calling score for separating CC from INC among listed true fouls, the discrimination
counterpart of the propensity; SA3 and SA4 are in Sections S7.2–S7.3, with the configurations
R1 (a drive at more than 5 ft/s against a defender without legal guarding position and outside
the restricted area), R2 (a screen contact with the screener moving off the screened defender’s
path at 1.5 ft/s or more) and R3 (the ball close to the offensive player and rising against a
defender without legal guarding position) built from the predicates of Section S3.4. Table S23
gives the results. SA1 is in the insufficient zone again. SA2, and N1, which applies SA2’s
contrast within two small strata, are the AUC-type results that leave the neighbourhood of
one half — inconclusive under the three-zone rule, applied for orientation only, and without a
rule the statement that the propensity is not flat in the score, under the conditions of Section
5.4 of the main text, which survives re-linking the calls by the non-call path and removing the
role-mismatched records (Section S10.2).
   Four controls were registered with stated expectations: N1, that among true fouls the
separation of CC from INC should be higher when the comment names body contact than
when it names arm or hand contact, since the centroid sees the former and not the latter (body
parts from the validated extraction of Section S2.4); N2, that an unrelated offence–defence pair
closest to each other at the same moment should give an interval containing 0.5; N3, that the
play’s own pair 3–4 s before the window end should give an AUC clearly below the main test;
N4, that whether a non-contact violation was missed should be unrelated to contact geometry.
N2 and N4 behave as expected. N1 is non-informative: the body stratum (0.648 [0.472, 0.814],
on 86 CC and 12 INC) lies above the arm stratum (0.632 [0.498, 0.759], on 132 and 30), which
satisfies the wording of the expectation, but the values are almost equal, the cells small and
the intervals almost coincident. N3 is uninformative for a reason the registration did not
anticipate: the main test is itself near one half, so there is no contrast for the time shift to
remove. The controls therefore do not say whether the null is a failure of information or of
method; the design-level answer is the one of Sections 4.5 and 5.5 of the main text.

S7.6    The calling propensity along the index
The registered propensity e = P (called | foul, z) on the listed true fouls, at (f, κ) = (0, 1),
rises with the calling score at 0.390 [0.220, 0.577] per unit of z (registered computation,
500 resamples; [0.234, 0.561] with 2,000); the completeness gradient that would cancel it is


                                                  44
              Table S23: Registered AUC-type analyses: plan and result. Intervals are 95 %
              game-clustered bootstrap intervals; the zone is that of the registered three-zone
              rule, which governs the main test alone.

 Analysis      Comparison           n pos / n     Registered        AUC [95 % CI]          Reading
               (positive vs         neg; games    expectation
               negative class)
 Main test      INC vs CNC,         109 /         three-zone rule   0.469 [0.415, 0.526]   insufficient zone:
                logistic score      1,101; 216                                             by the
                                                                                           pre-registered
                                                                                           criterion, no
                                                                                           strong directional
                                                                                           separation among
                                                                                           the listed plays
 SA5            INC vs CNC,         109 /         same rule,        0.471 [0.411, 0.534]   insufficient zone
                gradient-           1,101; 216    reported alone
                boosting score
 SA1            INC vs CNC,         45 / 662;     reported;         0.455 [0.364, 0.545]   as the main test
                shooting and        198           subset defined
                screen subset                     from the
                                                  reports’ text
 SA2            CC vs INC,          445 / 109;    reported          0.640 [0.580, 0.699]   the propensity is
                listed true fouls   189                                                    not flat in the
                                                                                           score, under the
                                                                                           conditions of
                                                                                           Section 5.4 of the
                                                                                           main text
 N1, body       CC vs INC           86 / 12; 73   higher than the   0.648 [0.472, 0.814]   non-informative:
 contact                                          arm stratum                              strata nearly
 named                                                                                     equal, small cells
 N1, arm        CC vs INC           132 / 30;     near 0.5          0.632 [0.498, 0.759]   non-informative
 or hand                            109
 contact
 named
 N2,            INC vs CNC          109 /         interval          0.503 [0.437, 0.567]   as expected
 unrelated                          1,090; 216    contains 0.5
 pair
 N3, time       INC vs CNC          92 / 967;     clearly below     0.518 [0.456, 0.585]   uninformative: the
 shift 3–4                          213           the main test                            main test is itself
 s                                                                                         near 0.5
 N4, non-       missed vs           32 / 45; 62   interval          0.522 [0.386, 0.657]   as expected
 contact        correct                           contains 0.5
 violations



γ ∗ = −0.390. The observed called shares by eighths of the score, against the fitted propensity,
are in Table S58 (Section S10.3).

S7.7    Tipping ratios and the whole-game extrapolation
Under A3, with logit e lowered by δ outside the review scope (Table 2 of the main text)
and P (D | z) recalibrated on the segments outside the review scope, the share of true fouls
called over the rest of the game and the uncalled true fouls per game outside the scope are in
Table S25. The spread across δ is the point of the table: a quantity for the whole game depends
on an assumption the data cannot check; Section S9.3 gives one model-implied example of
what such a transport might be worth.



                                                       45
             Table S24: Tipping points for differences (Figure 3 of the main text): the
             share of listed true fouls called inside and outside each registered configuration,
             and the registered relative completeness ρ∗ = κin /κout that would cancel the
             difference (300-resample game-cluster intervals, the registered record), with
             the intervals from 2,000 resamples and by profile likelihood (records treated as
             independent; exploratory). The score-adjusted ratios are in Table 5 of the main
             text and Table S63.

 Configuration                           CC share          ρ∗ [95 % CI],       2,000               Profile
                                         inside /          registered          resamples           likelihood
                                         outside
 R1: drive, no legal guarding            0.928 / 0.788     0.29 [0.08, 0.62]   [0.06, 0.61]        [0.10, 0.67]
 position, outside the restricted
 area
 R2: screen contact, screener            0.574 / 0.839     3.87 [2.25, 6.54]   [2.26, 6.70]        [2.25, 6.64]
 moving off the defender’s path
 R3: ball close to the offensive         0.876 / 0.792     0.54 [0.25, 0.86]   [0.25, 0.93]        [0.26, 1.01]
 player and rising, no legal
 guarding position

             Table S25: Whole-game extrapolation (additional, registered): e shifted by δ
             on the logit scale, P (D | z) recalibrated outside the review scope.

       δ        Share of true fouls called outside the    Uncalled true fouls per game outside the
                review scope                              review scope
       −0.5     0.868                                     4.98
       0        0.800                                     8.22
       +0.5     0.708                                     13.54


S7.8       Review budget
The practical question behind the main test — if the league could review only k plays, which
ones? — was answered on the analysed records, since only on listed plays is an error observable;
an error is an assessment of IC or INC. Ordering the records by the model’s disagreement
with the floor — 1 − p̂ for a called play, p̂ for a non-called one — catches 3, 7 and 13 errors
at k = 50, 100 and 200, no better than random order (4.4, 8.8 and 17.3 on average, with
5th–95th percentile bands of [1, 8], [4, 14] and [11, 24]); ordering by the error rate of the
play’s play-type-by-call-status cell, estimated on the other folds’ games, catches 7, 17 and 34
(Table S26). The by-type order is a reference and not a recommendation, because the play
type is assigned partly from the comment wording (pitfall 3, Section S4.3), so that ordering
uses information written after the assessment. The result is consistent with the main test:
within the plays the league chose to list, the calling score does not say which assessments were
errors, and no ordering estimated among listed plays says how it would rank the plays the
reviewers did not list.

S7.9       Sensitivity variants
Each registered variant (Section S7.1) changes one choice of the pipeline. Every one leaves the
main test in the insufficient zone: across the thirteen variants with an interval the AUC ranges


                                                     46
           Table S26: Errors (IC or INC) caught among the first k reviews of the analysed
           records (registered, descriptive). The by-type order uses the play’s type, which
           is assigned partly from the comment wording (pitfall 3, Section S4.3), so it is a
           reference and not a recommendation.

       k      Disagreement-        By foul type (other-fold       Random: mean [5th, 95th
              score order          cell error rates)              percentile]
       50     3                    7                              4.4 [1, 8]
       100    7                    17                             8.8 [4, 14]
       200    13                   34                             17.3 [11, 24]




           Table S27: Sensitivity analyses: the main test and SA2 under each registered
           variant (95 % game-clustered bootstrap intervals), with the propensity slope
           re-estimated at the level of records under the same variants (exploratory; CC
           / INC records in brackets). The two variants marked † cannot change the
           main test by construction (they act only on called plays or on windows that
           end at a whistle) and reproduce the primary estimate exactly. The slope was
           not recomputed for the temporal-transport variants, which need the calling
           model refitted on all segments, nor for the forced-feature sample and the linkage
           weights; the segment-level linkage-weighted slope is in Section S10.2.

Variant                     Main test AUC      Zone           SA2 AUC [95 %       Propensity slope
                            [95 % CI]                         CI]                 [95 % CI] (CC / INC)
Primary                     0.469 [0.415,      insufficient   0.640 [0.580,       0.391 [0.231, 0.562]
                            0.526]                            0.699]              (445 / 109)
Usability ≥ 0.75            0.463 [0.407,      insufficient   0.652 [0.589,       0.424 [0.252, 0.619]
                            0.520]                            0.715]              (341 / 95)
Usability ≥ 0.9             0.443 [0.379,      insufficient   0.656 [0.581,       0.461 [0.272, 0.655]
                            0.506]                            0.729]              (221 / 74)
Calls with an exact onset   0.469 [0.415,      insufficient   0.550 [0.422,       0.165 [−0.160, 0.550]
only †                      0.526]                            0.684]              (21 / 109)
Segment thresholds          0.482 [0.428,      insufficient   0.641 [0.585,       0.430 [0.272, 0.611]
2.5/3.5 ft                  0.534]                            0.698]              (418 / 100)
Segment thresholds          0.467 [0.415,      insufficient   0.642 [0.583,       0.386 [0.245, 0.551]
3.5/4.5 ft                  0.519]                            0.697]              (455 / 113)
5 Hz features               0.467 [0.414,      insufficient   0.657 [0.598,       0.437 [0.276, 0.599]
                            0.519]                            0.714]              (445 / 109)
Window end at the last      0.469 [0.415,      insufficient   0.641 [0.582,       0.394 [0.234, 0.576]
running frame †             0.526]                            0.700]              (445 / 109)
Window end 0.2 s earlier    0.465 [0.414,      insufficient   0.649 [0.594,       0.345 [0.184, 0.481]
                            0.517]                            0.705]              (445 / 109)
Plays with a post-window    0.470 [0.414,      insufficient   0.643 [0.580,       0.413 [0.265, 0.600]
hole excluded               0.527]                            0.704]              (403 / 107)
Temporal transport          0.484 [0.373,      insufficient   0.658 [0.524,       not recomputed
(train before 2016-01-04)   0.601]                            0.778]
Temporal transport,         0.484 [0.374,      insufficient   0.659 [0.525,       not recomputed
same games cross-fitted     0.602]                            0.778]
Gradient-boosting score     0.471 [0.411,      insufficient   0.661 [0.601,       0.415 [0.280, 0.610]
                            0.534]                            0.715]              (445 / 109)
Forced-feature sample       0.447 [0.395,      insufficient   —                   —
                            0.496]
Linkage weights (point      0.453              —              —                   —
estimate)




                                                   47
from 0.443 to 0.484 and every interval lies inside (0.35, 0.65). SA2 moves between 0.550 and
0.661 and keeps its point estimate above one half throughout, but under the variant that keeps
only the calls with an exactly observed whistle onset — 21 correct calls — its interval, [0.422,
0.684], contains 0.5 (Table S27). The propensity slope, re-estimated under the same variants
as an exploratory check, behaves in the same way: between 0.345 and 0.461 with every interval
excluding 0, except under the exact-onset variant, 0.165 [−0.160, 0.550] (exploratory; Section
5.4 of the main text).


S8      The selection of the listed non-calls (exploratory)
S8.1     Listed non-calls against the unlisted uncalled segments
The reports list only the material non-calls, so the correct non-calls are not a random sample
of the uncalled segments, and the main test compares two selected sets. The review scope
makes the selection measurable, because every contact inside it is observed: the listed non-calls
can be compared with the uncalled segments that the reports do not list. The analysis takes
the 221 games that contain analysed records — one report game of the 222 has review-scope
segments but no analysed record with a prediction, and contributes only two segments — and
all 24,511 segments of the review scope in those games, 628 of them called. The comparison
group U is the 22,667 uncalled segments that are linked to no record of the reports — the
confirmatory, sensitivity, pilot and unusable records are all excluded — so U is the ordinary
uncalled traffic of the closing minutes. Table S28 gives the separations.
            Table S28: Out-of-fold calling probability separating each group of listed
            plays from the unlisted uncalled segments U of the review scope, with the two
            registered comparisons for reference (95 % game-clustered bootstrap intervals).

       Comparison (positive vs negative class)    AUC [95 % CI]          n pos / n neg    Games
       CNC vs U                                   0.732 [0.717, 0.747]   1,101 / 22,667   221
       INC vs U                                   0.713 [0.658, 0.761]   109 / 22,667     221
       CC vs U (reference)                        0.834 [0.815, 0.851]   445 / 22,667     221
       INC vs CNC (main test, reference)          0.469 [0.415, 0.526]   109 / 1,101      216


   Both kinds of listed non-call stand well apart from the unlisted uncalled segments, and
by almost the same margin. Ranked by the calling probability, 41 % of the correct non-calls
and 35 % of the missed fouls fall above the 90th percentile of U (55 % of the called fouls
do), where 10 % would fall without selection; the median out-of-fold calling probability is
0.009 in U , 0.027 for INC, 0.031 for CNC and 0.063 for CC; and across the deciles of U the
distributions of INC and CNC are almost superimposed (Figure S6, right). Removing from
U the segments of the same pair within 3 s of a linked contact, which could be fragments of
listed plays, changes nothing: 0.732 [0.717, 0.747] and 0.713 [0.659, 0.762].

S8.2     Listed non-calls against contested unlisted segments
Table S28 could be read as showing that the null of the main test reflects the structure of the
review rather than an absence of information in geometry. That reading does not hold, for the

                                                  48
                                                                                                                Where listed plays fall in U
                       Review scope: called-ness by group                                                        (dotted: no selection)
          0.8
                    U (unlisted uncalled) (n=22667)         INC (n=109)                                      CNC
          0.7       CNC (n=1101)                            CC (n=445)                          0.5          INC
                                                                                                             CC
          0.6
                                                                                                0.4




                                                                           share of the group
          0.5
density




                                                                                                0.3
          0.4

          0.3                                                                                   0.2

          0.2
                                                                                                0.1
          0.1
                                                                                                0.0
          0.0
                  −8          −6          −4           −2              0                                1   2     3   4    5   6   7    8      9   10
                           logit of out-of-fold P(called)                                             decile of the unlisted uncalled segments (U)


                 Figure S6: The selection of the listed non-calls (exploratory, not registered).
                 Left: the distribution of the logit of the out-of-fold calling probability for the
                 unlisted uncalled segments of the review scope (U), the correct non-calls (CNC),
                 the missed fouls (INC) and the correct calls (CC). Right: the share of each
                 listed group falling in each decile of U; the dotted line at 0.1 is the share without
                 selection. INC and CNC are almost superimposed and both concentrate in the
                 top deciles of U.


reason that Table S29 makes visible. Most of U is mere proximity; what the main test needs
for comparison is the set of unlisted segments that are contested. Against the unlisted uncalled
on-ball segments with a closest centroid distance of at most 1 ft (n = 890), the listed missed
fouls score 0.205 [0.159, 0.254] and the listed correct non-calls 0.245 [0.224, 0.266]; against the
unlisted contested on-ball drives of Section 5.1 of the main text (n = 295), 0.156 [0.110, 0.207]
and 0.204 [0.179, 0.227]. The listed non-calls, correct and incorrect alike, are less call-like than
the contested segments the reports do not list.

                 Table S29: Listed non-calls against three sets of unlisted uncalled segments
                 of the review scope (exploratory; 95 % game-clustered bootstrap intervals; the
                 INC-against-U intervals here, in Table S28 and in Section S8.1 come from
                 separate bootstrap runs).

           Comparison set                                   n          INC vs set                                     CNC vs set
           All unlisted uncalled segments (U )              22,669     0.713 [0.659, 0.765]                           0.732 [0.717, 0.747]
           Unlisted on-ball segments, closest               890        0.205 [0.159, 0.254]                           0.245 [0.224, 0.266]
           distance ≤ 1 ft
           Unlisted contested on-ball drives                295        0.156 [0.110, 0.207]                           0.204 [0.179, 0.227]


          Table S29 counts 22,669 unlisted uncalled segments, every report game in the review scope,
and Table S28 22,667, the games with an analysed record; the point AUC is the same.
          The reading that survives is narrower. Among uncalled segments the calling score measures
whether a contact is a contested one, and the reviewers list contested segments of both kinds;
within those segments, the score stops. The data cannot separate the two explanations of
why it stops — that the reviewers select on the same information the score uses, or that a


                                                                  49
centroid cannot see what distinguishes a legal contested contact from an illegal one — and we
do not choose between them. Two cautions apply to the comparison itself: U may contain
missed fouls that the reviewers did not list, which makes U an impure set of non-fouls, with
an effect on the INC-versus-U separation whose direction depends on where those misses lie
on the score; and the analysis was designed after the results were known and has none of the
protection of the registered tests.

S8.3    The benchmark of the main test
The model-implied values use the review-scope segments and four logistic regressions on the
calling score z: the calling probability P (call | z); the registered single-index propensity logit e =
a + bz, fitted on the listed true fouls with κ = 1; from these, π(z) = min{P (call | z)/e(z), 1}
and the probability that an uncalled unit is a true foul, q1 (z) = (π − P (call))/(1 − P (call));
and the listing probability of uncalled units, sel(z), whose slope of 0.687 per unit of z is the
selection slope — the odds of being listed roughly double per unit of the score. sel is fitted on
all listed uncalled units and stands in for the non-foul listing gradient. With case weights q1 and
sel · (1 − q1 ) on the uncalled units — complete listing of misses, non-fouls selected — the AUC
of z is the benchmark of the main test under complete listing. Substituting the A1-identified e
and π directly into other listing mechanisms is inconsistent with those mechanisms and is not
used; Section S8.4 solves them consistently.
   A score with no information. Keeping e(z) and q(z) fixed, the prevalence is flattened by
a power, πt ∝ π t , rescaled to the same mean and capped at 1, from the identified gradient
(t = 1) to a flat prevalence (t = 0), under which the score carries no information about
fouling. Table S30 gives the implied AUC. Under complete listing the uninformative value is
0.197 [0.173, 0.224] (200 resamples, q from the correct non-calls) and the identified gradient
gives 0.411 [0.357, 0.472], with the observed 0.469 [0.415, 0.526] inside the latter interval.
Neither value is evidence about the score, for the two reasons of Section 4.5 of the main
text: the informative value is a smoothed restatement of the two sets compared — rebuilt
from the 435 listed correct calls on the matched population it is 0.475, against an observed
segment-level AUC of 0.470 (105 INC, 1,064 CNC) — and the uninformative value implies a
calling probability rising at about the propensity’s slope, 0.39 per unit of the score, against the
observed 0.91, a different score in different data. Table S30 is computed on all review-scope
segments, including the 120 calls that the reports list as take or other fouls; these sit low on
the calling score, which is why the quantities move between the two populations (the 146
called segments without an analysed record are less call-like than the listed correct calls, AUC
0.67, carried by the take calls: 0.726 for the 123 without any record, 0.304 and 0.416 for the
pilot and unusable records). Every value from here on is on the matched population. The
synthetic counterpart of Table S30 is Table S16 (Section S5.3).

S8.4    The listing mechanism and the information in the score
Complete listing. With the analysed records as the listed ones (label V · R), the prevalence
ratio between the 90th and 10th percentiles of the score is 12.06 [9.79, 14.85] (2,000 resamples)


                                                  50
           Table S30: Model-implied INC-versus-CNC AUC of the calling score over the
           review scope with the prevalence gradient varied from the A1-identified one
           (power 1) to flat (power 0), under complete listing of misses (exploratory, not
           registered). The prevalence ratio is the prevalence at the 90th percentile of the
           score over that at the 10th. Bootstrap intervals (200 game-cluster resamples, q
           from the correct non-calls): flat 0.173–0.224, identified 0.357–0.472; observed
           main test 0.469 [0.415, 0.526] on records, 0.468 on segments; the identified
           value rebuilt from the listed correct calls alone is 0.473. Computed on all
           review-scope segments, including the 120 calls that the reports list as take or
           other fouls; on the matched population the rebuilt value is 0.475 against an
           observed 0.470, and Tables S33 and S34 give the model-implied values there. A
           proportional-selection column computed with the A1-identified quantities would
           be inconsistent with its own mechanism; Table S33 gives the consistent solution.

           Prevalence         Prevalence        Complete listing, q    Complete listing, q
           gradient           ratio, 90th /     from all listed        from correct
           (power)            10th percentile   uncalled               non-calls only
           1.0                8.3               0.415                  0.411
           0.75               4.9               0.348                  0.344
           0.5                2.9               0.290                  0.286
           0.25               1.7               0.241                  0.238
           0.0                1.0               0.200                  0.197


with false calls set to zero under the linear logit and 19.68 [12.61, 35.43] under 3-df natural
splines (Section S10.3), with the calling slope 0.91, false calls included, against the propensity
slope 0.390. With the false calls from the incorrect share of the listed calls, which rises from
5.8 % at the 10th percentile to 7.7 % at the 90th (slope 0.10), the ratio is 11.81; a false-call
rate held constant at 0.002 per non-foul segment gives 36.2 and is not favoured by the incorrect
calls, a fit on 36 calls without an interval. Weighted for the pilot draw and the linkage rates,
the propensity slope is 0.440 and the ratio 10.83; weighted for retention by assessment, the
slope is 0.389 [0.222, 0.556].
   Proportional selection of misses and non-fouls. Under this scenario missed fouls are listed
with probabilities proportional to those of non-fouls at the same score. The league’s description
of the listing (material, noticeable or controversial plays) motivates it but does not imply it: the
data give the joint listing and linkage of the label, proportionality is an added assumption, and
the scale is not identified. Solved consistently, the scenario is a completeness κ(z) = c qnf (z),
with qnf the listing probability of uncalled non-fouls, and e, π and κ are found jointly so
that the fitted listing of uncalled segments is reproduced exactly; where c qnf would exceed 1,
completeness is capped at 1 and the listing of non-fouls there is solved with every uncalled true
foul listed, so every row reproduces the listing and no segment needs a negative qnf . The scale
c is not identified: the implied numbers of listed misses and correct non-calls are the same
                                     P
at every scale — the misses equal        p (1 − ẽ)/ẽ whatever κ is — but the prevalence gradient
depends on it, because π = p/e and e approaches 1 at high scores. Under V · R (Table S33)
the cap first binds at c = 2.34 (2.00 with the retention weights), at c = 2.21 = 1/ max q the
most call-like miss is listed with probability 0.95, and at c = 5 and 10 completeness is capped
for 2.3 % and 10.2 % of the segments; the ratio is 0.98 [0.67, 1.52] at c = 1, 1.24 at c = 2,
1.29 at c = 2.21, 2.01 at c = 5 and 3.15 at c = 10, the intervals containing 1 up to c ≈ 2; the


                                                  51
implied test value is 0.457 at every scale (0.452 with false calls from the incorrect share), close
to the observed 0.470. Both lie below one half because the listing selects call-like non-fouls
and because the test conditions on non-calls while the propensity rises with the score.
   The label of the main text. Table S31 (first-record rule) uses as listed every uncalled
segment linked to a listed non-call of any retention status (the label Ṽ = V L, listed and linked,
Table 4 of the main text; Table S50 gives the labels and weights by segment class). It describes
the league’s listing only if the ratio of the linkage probabilities of missed calls and non-fouls
does not vary with the score, which the linkage slopes of Section S10.2 do not contradict
where they can be studied. The propensity slope is 0.427 and the listing slope 0.684; the cap
first binds at c̃ = 2.27, so no cap is needed up to c̃ = 1/ max q = 2.15; the implied AUC is
0.440 [0.377, 0.500] under every mechanism, against an observed 0.467 on these segments;
and the implied counts are 136.3 INC and 1,080.1 CNC against 119 and 1,097 (+15 % and
−1.5 %), from 100 game-cluster resamples. With the 5 INC and 46 CNC in-frame candidates
of Section S10.2 added (124 and 1,142 listed segments), the slope is 0.453, the complete-listing
ratio 10.80 [8.96, 12.82], the proportional-selection ratios 0.87 [0.59, 1.23], 1.10 [0.74, 1.52] and
1.15 [0.79, 1.61], and the implied AUC 0.441 [0.374, 0.498]. The readings of the V · R version
hold.
   Listing, detection and linkage. Three steps stand between a play and the label of the
listing model: the league lists it (V ), the detector puts the pair’s contact into the detected
frame of segments (T ), and the play is matched to its segment inside the frame (L). The
target population of p, π and the listing model is the detected frame, the 24,393 segments
of the matched population. Report rows not linked to a matched segment enter no model:
the play-level count 0.777 uses every row, and the augmented segments (0.784) add the calls
and missed calls among them, each as a segment of its own — 124 CC (113 unlinked, 11
linked outside the matched scope), 9 IC (8 and 1) and 45 INC — without the unlinked CNC
(Section S10.1). Of the unlinked rows, 36 INC (24 with no segment of the pair near the
reported clock, 12 in tracking holes), 249 CNC (132 and 117) and the 113 CC and 8 IC that
no segment carries lie outside the frame.
   One label rule for segments. A segment can carry more than one linked record (Sec-
tion S10.2). Under a single rule, a called segment is CC if it carries a CC record and IC
otherwise, its non-call records being call-status conflicts that are kept apart and not used;
an uncalled segment is INC if it carries an INC record and CNC otherwise; and same-class
duplicates collapse. The labelled segments are then 467 CC, 38 IC, 123 INC and 1,093 CNC,
against 454, 37, 119 and 1,097 under the first-record rule of Table 4 of the main text, under
which the 11 records that contradict the play-by-play call label (Table S50) are treated as
unlinked. Under the single rule a missing label is a pure matching failure, so the in-frame
linkage rates are the labelled segments over the labelled segments plus the distinct in-frame
candidate segments of unlinked listed plays: lCC = 467/467 = 1, since no unlinked call has
an in-frame candidate, lINC = 123/128 = 0.961 and lCNC = 1,093/1,138 = 0.960; a wide
variant that also counts the unresolved names and the other near-clock cases as in frame gives
123/132 = 0.932 and 1,093/1,176 = 0.929. The rates of 0.954 and 0.952 in Section S10.2 refer
instead to every listed non-call whose pair has a segment within ±6 s.


                                                 52
   Joint and league parameters. With these rates constant along the score, the propensity
fitted on linked true fouls has odds e/(1 − e) · lCC /(κ lINC ), and uncalled true fouls and non-
fouls carry the label with probabilities κ lINC and qnf lCNC . Under proportional selection at
league level, κ = min(c qnf , 1), the joint completeness is min(c̃ q̃nf , lINC ), with the joint scale
c̃ = c lINC /lCNC and the joint cap lINC ; the ratio lCC /lINC adds only an intercept to the logit
propensity, so it leaves the propensity slope unchanged, and lINC /lCNC rescales c; the intercept
does not rescale π(z) = p(z)/e(z) uniformly, so there is no general guarantee for the prevalence,
and in these data the league readings agree with the joint ones (Table S32). Table 4 of the
main text and Table S31 set every l to 1: they are the joint reading, whose complete row is
complete joint listing (κ lINC = 1) with equal linkage of CC and INC and whose scale is c̃.
The reference scale is the cap onset, the smallest scale at which the listing of misses reaches
1 on some segment: c̃0 = 2.27 for the joint reading under either label rule (prevalence ratio
1.14 there under the first-record rule, 1.16 under the single rule), and for the league c0 (not
the intercept c0 of the simulations of Section S5), the smallest c at which c qnf reaches 1, with
qnf = q̃nf /lCNC the solved listing of non-fouls: 2.18 in the frame and 2.10 in the wide variant.
Table S32 gives, under the single rule, the joint reading and the league reading in the frame
(Panel A) and the wide variant (Panel B). With in-frame linkage constant along the score,
the league’s own listing lies within 0.12 (prevalence ratio) and 0.007 (share called) of the joint
reading under complete listing (wide variant: 0.22 and 0.012, from the unrounded values). The
label rule moves Table 4 by at most 0.09 on the complete-listing ratio (11.36 against 11.27)
and 0.03 on the proportional-selection ratios, and the implied AUC by 0.003; the observed
INC-vs-CNC AUC is 0.470 on the 123 / 1,093 segments of the single rule, against 0.467 on
the 119 / 1,097 of the first-record rule. Under the single rule, complete league listing gives a
prevalence ratio of 11.24 [9.23, 13.67] against the joint 11.36, and a share called of 0.781 [0.743,
0.815] against 0.788 (2,000 resamples, linkage rates re-estimated in each); under proportional
selection every interval contains 1 up to c0 ; and the implied listed and linked INC / CNC
are 136.7 / 1,079.6 in every row, against 123 / 1,093 observed. Under the primary in-frame
linkage, the league reading differs from the joint reading under the same label rule by 0.12 on
the prevalence ratio and 0.007 on the share, and by at most 0.02 on the proportional-selection
ratios (wide variant: 0.22, 0.012 and 0.03). Label rates taken over all report rows under the
first-record rule (the rows whose segment carries the label: 454/591, 119/170 and 1,097/1,475)
would give 10.98, 0.773 and 0.93–1.21; they correct the propensity with losses from outside
the frame while p and π stay on it, which is a scenario that needs the out-of-frame plays
transported into the frame, not a league estimate on the same population.
   Category counts. The fit can be checked against the counts by category (Table S34). On
the matched population the analysed segments hold 105 listed missed calls and 1,064 listed
correct non-calls, or 163.8 and 1,425.4 with the retention weights of Section S10.2 (1,075 and
1,440.2 on all review-scope segments); the analysed correct non-calls number 1,084 in all, nine
of them outside the review scope by the segment’s own clock and counted in the segment-level
test of Table S56, and 11 whose non-call record contradicts the play-by-play call are treated as
unlinked. Under complete listing the correct non-calls are fitted within 3 % in every version
(1,046.1 against 1,064, the implied total 1,169.0 equal to the observed by construction; 1,408.2


                                                 53
            Table S31: Listed uncalled review-scope segments implied by the fitted models
            under the first-record label of Table 4 of the main text (exploratory), by listing
            of missed fouls: implied INC / CNC, prevalence ratio (π at the 90th over the
            10th percentile of the score), share of true fouls called and implied INC-vs-CNC
            AUC. Population: the detected frame, the 24,393 segments of the population
            matched to the play set (508 called). Label: every uncalled segment linked to a
            listed non-call of any retention status (listing and in-frame linkage jointly), a
            segment with several records taking its first (119 INC, 1,097 CNC; observed
            AUC 0.467). Parameters: the joint reading of Table 4 (complete joint listing;
            joint scale c̃; completeness capped at 1); without weights; false calls set to zero.
            Last row, a sensitivity: the 5 INC and 46 CNC in-frame candidates (on 5 and
            45 distinct segments) added to the label (proportional selection at c̃ = 1, 2,
            1/ max q: 0.87, 1.10, 1.15; dashes: not computed). The same quantities under
            the single label rule: Table S32. Unlinked rows: Section S10.2.

 Listing of missed fouls           Implied listed   Prevalence      Share of       Uncalled        Implied
                                   INC / CNC        ratio, 90th /   true fouls     true fouls      INC-vs-
                                                    10th            called         per game        CNC AUC
                                                    percentile
 Complete joint listing            136.3 /          11.27           0.789          0.61            0.440
                                   1,080.1
 Proportional selection, c̃ = 1    136.3 /          0.86            0.140          14.1            0.440
                                   1,080.1
 Proportional selection, c̃ = 2    136.3 /          1.08            0.232          7.6             0.440
                                   1,080.1
 Proportional selection,           136.3 /          1.11            0.244          7.1             0.440
 c̃ = 1/ max q (2.15)              1,080.1
 Proportional selection, c̃ = 5    136.3 /          1.74            0.419          3.2             0.440
 (capped at 1)                     1,080.1
 Proportional selection, c̃ = 10   136.3 /          2.75            0.578          1.7             0.440
 (capped at 1)                     1,080.1
 Sensitivity: label with the       —                10.80           —              —               0.441
 in-frame candidates (124 /
 1,142 listed); complete joint
 listing



against 1,425.4 weighted, the implied total 1,542.7 falling 2.9 % short of the weighted 1,589.2
because unlisted segments keep a weight of one), and the misses within 9–18 %: 123.0 against
105 (+17 %), 114.2 (+9 %) with false calls from the incorrect share, 144.4 (−12 %) and 134.5
(−18 %) against the weighted 163.8. The implied counts are the same under every mechanism
and scale, so they cannot discriminate between the mechanisms. The retention-weighted rows
reweight the analysed records to all report rows, while the non-analysed linked segments stay
unlisted with weight 1, so those segments count on both sides; they also assume that the
unlinked events resemble the linked ones, and are a labelled sensitivity only: under proportional
selection the ratio is 1.03 at c = 1, 1.34 at c = 2, 2.22 at c = 5 and 3.67 at c = 10, and the
implied test value 0.462–0.466 (0.452–0.457 unweighted).

S8.5     A completeness that rises with the score
Table S35 gives the prevalence ratio under κ(z) = exp{γ(z − zmax )}, with zmax = 0.055 the
largest calling score in the review scope, so that completeness is 1 at the most call-like segment
and below 1 elsewhere — a special case of κ(z) = min{1, κ0 exp[γ(z − z0 )]}. The gradient


                                                     54
            Table S32: The quantities of Table S31 under the single label rule of Sec-
            tion S8.4 (exploratory): implied INC / CNC, prevalence ratio, share of true fouls
            called and implied INC-vs-CNC AUC. Population as in Table S31; label: 123
            INC, 1,093 CNC (observed AUC 0.470). Panel A, the joint reading (complete
            joint listing; joint scale c̃) and the league reading with in-frame linkage constant
            along the score (league scale c, cap onset c0 ); Panel B, the league reading at
            the wide in-frame rates. Without weights; false calls set to zero. Intervals:
            2,000 game-cluster resamples; in the league rows the in-frame linkage rates
            are re-estimated in each resample (lINC 0.927–0.991, lCNC 0.949–0.971 across
            resamples), the joint rows have none to estimate, and the scale c and the cap
            onset c0 are fixed scenario values; dashes: not reported.

 Listing of missed fouls                   Implied listed    Prevalence ratio,   Share of true   Implied
                                           INC / CNC         90th / 10th         fouls called    INC-vs-CNC
                                                             percentile                          AUC
 Panel A: joint reading and
 league reading in the frame
 (league rows: in-frame linkage
 CC 1, INC 0.961, CNC 0.960)
 Joint: complete joint listing             136.7 / 1,079.6   11.36 [9.37,        0.788 [0.751,   0.443 [0.385,
                                                             13.81]              0.822]          0.501]
 Joint: proportional selection, c̃ = 1     136.7 / 1,079.6   0.88 [0.60, 1.27]   0.140 [0.114,   0.443
                                                                                 0.173]
 Joint: proportional selection, c̃ = 2     136.7 / 1,079.6   1.10 [0.74, 1.61]   0.233 [0.191,   0.443
                                                                                 0.284]
 Joint: proportional selection,            136.7 / 1,079.6   1.14 [0.76, 1.65]   0.245 [0.201,   0.443
 c̃ = 1/ max q (2.15)                                                            0.298]
 Joint: proportional selection, c̃ = c̃0   136.7 / 1,079.6   1.16 [0.78, 1.69]   0.255 [0.209,   0.443
 (2.27)                                                                          0.309]
 League in the frame: complete league      136.7 / 1,079.6   11.24 [9.23,        0.781 [0.743,   0.443
 listing                                                     13.67]              0.815]
 League in the frame: proportional         136.7 / 1,079.6   0.88 [0.60, 1.27]   0.140 [0.115,   0.443
 selection, c = 1                                                                0.174]
 League in the frame: proportional         136.7 / 1,079.6   1.10 [0.74, 1.59]   0.233 [0.192,   0.443
 selection, c = 2                                                                0.284]
 League in the frame: proportional         136.7 / 1,079.6   1.14 [0.77, 1.66]   0.247 [0.204,   0.443
 selection, c = c0 (2.18)                                                        0.301]
 Panel B: league reading in the
 frame, wide variant (CC 1, INC
 0.932, CNC 0.929; c0 = 2.10)
 Complete league listing                   136.7 / 1,079.6   11.15               0.776           0.443
 Proportional selection, c = 1, 2, c0      136.7 / 1,079.6   0.88, 1.10, 1.13    —               0.443



falls to 3.55 at γ = 0.38, where completeness differs by the extended grid’s largest ratio, 3.33,
between the 10th and 90th percentiles of the score (Section S10.5; 3.147 units apart on the
matched population); to 1.46 at γ = 0.59; vanishes at γ ≈ 0.68 [0.59, 0.79], about the listing
slope of uncalled segments (0.77 [0.66, 0.95] with spline fits; Section S10.3); and is 0.97 at
γ = 0.687, that slope; the slope of the propensity is a lower bound under the same γ. The
proportional-selection form is a different one: qnf is solved from the logistic listing model of
uncalled segments and is not itself logistic; across the 10th–90th percentile range its log-slope
is 0.65–0.68, below the listing slope. In this form the prevalence rises with the score only
if completeness rises by less than about 0.7–0.8 per unit; beyond that it falls, which is still
information about fouling, with the opposite sign. The threshold depends on the anchor: with
completeness reaching 1 at the 90th percentile of the score (z0 = −2.73) the ratio reaches 1


                                                       55
              Table S33: Proportional selection at different scales on the segment population
              matched to the play set, with the analysed records as the listed ones (label V · R;
              Table 4 of the main text uses every linked record), without weights and with
              false calls set to zero (exploratory, not registered): completeness κ(z) = c qnf (z),
              solved jointly with e and π so that the fitted listing probability of uncalled
              segments is reproduced exactly; c = 1 gives equal listing probabilities, and
              c = 2.21, the reciprocal of the largest listing probability of uncalled segments,
              lists the most call-like miss with probability 0.95; the cap first binds at c = 2.34,
              and binds for 2.3 % of segments at c = 5 and 10.2 % at c = 10, with the listing
              of non-fouls solved from the capped equation. 95 % game-cluster intervals from
              100 resamples (none for the implied AUC at c = 5, 10). Observed listed uncalled
              segments: INC 105, CNC 1,064.

     c       Largest     True                Prevalence          Implied         Share of     Implied
             κ           propensity          ratio, 90th /       INC-vs-CNC      true fouls   listed INC /
                         slope               10th percentile     AUC             called       CNC
     1       0.45        1.03 [0.89, 1.18]   0.98 [0.67, 1.52]   0.457 [0.397,   0.152        123.0 /
                                                                 0.527]                       1,046.1
     2       0.86        1.04 [0.89, 1.20]   1.24 [0.85, 1.94]   0.457 [0.397,   0.252        123.0 /
                                                                 0.527]                       1,046.1
     2.21    0.95        1.04 [0.89, 1.20]   1.29 [0.88, 2.03]   0.457 [0.397,   0.270        123.0 /
                                                                 0.527]                       1,046.1
     5       1           1.03 [0.89, 1.19]   2.01 [1.29, 3.00]   0.457           0.447        123.0 /
             (capped)                                                                         1,046.1
     10      1           0.96 [0.81, 1.13]   3.15 [2.07, 4.55]   0.457           0.606        123.0 /
             (capped)                                                                         1,046.1



at γ = 1.06 (3.78 at γ = 0.59, 2.93 at 0.687), and at the median (z0 = −4.66) no γ up to 2
removes the gradient (8.45 at 0.59, 7.87 at 0.687) — the same dependence on an unrecorded
scale as in Table S33. With every call listed the data identify the product of prevalence
and propensity; its split depends on the listing mechanism, which the test cannot determine
(Sections 5.4 and 5.5 of the main text).

S8.6        Screening coverage of the listed missed fouls
Taking the uncalled segments of the review scope in descending order of the calling probability,
the top 5 % contain 22 % of the league’s listed missed fouls, the top 10 % 35 %, the top 20 %
51 %, the top 30 % 64 % and the top 50 % 75 %. The coverage refers to the listed missed
fouls only; the coverage of missed fouls that the reviewers did not list cannot be known from
these data, and the figures describe where the listed non-calls sit in the distribution of the
score rather than a screening performance.


S9        The registered follow-up: late-game calling and screens
A second plan, registered after every first-stage result was known (Section 1 of the main text),
used the play-by-play calls of the full tracked season and a geometry-only calling score g as a
control to ask whether segments in the last two minutes of close games are called at a different
rate from segments with an equal geometric score elsewhere (the estimands are written L1–L5),
and how calls on screens relate to a centroid reading of the screen rule (B1–B5). The registered
primary estimate, L1, is an odds ratio of 1.331 [1.218, 1.454], which the registered reading

                                                         56
                           Table S34: Per-category fit on the segment population matched to the play
                           set, with the analysed records as the listed ones (label V · R; Table 4 of the
                           main text uses every linked record; the retention-weighted rows are a sensitivity
                           only: they count the non-analysed linked segments on both sides and assume
                           that report rows linked to no segment resemble the linked ones) (exploratory):
                           implied listed missed calls and correct non-calls among the uncalled segments,
                           with the prevalence ratio, the share of true fouls called and the implied test
                           value. Observed: 105 and 1,064; retention-weighted: 163.8 and 1,425.4. False
                           calls: zero, or from the incorrect share of the listed calls as a function of the
                           score. Without weights and with false calls set to zero the implied total equals
                           the observed 1,169 by construction; with the retention weights and false calls
                           from the incorrect share it is 1,542.7 against a weighted 1,589.2. At c = 5 and
                           c = 10 completeness is capped at 1 where c qnf exceeds 1, and the listing is still
                           reproduced exactly.




57
     Weights     False calls             Listing                   Implied       Implied       Prevalence       Share    Implied
                                                                   INC           CNC           ratio            called   AUC
     None        Zero                    Complete                  123.0         1,046.1       12.06            0.805    0.457
     None        From the incorrect      Complete                  114.2         1,060.7       11.81            0.804    0.452
                 share
     Retention   Zero                    Complete                  144.4         1,391.3       11.60            0.779    0.466
     Retention   From the incorrect      Complete                  134.5         1,408.2       11.37            0.778    0.462
                 share
     Retention   From the incorrect      Same gradient, c = 1      134.5         1,408.2       1.03             0.169    0.462
                 share
     Retention   From the incorrect      Same gradient, c = 2      134.5         1,408.2       1.34             0.278    0.462
                 share
     Retention   From the incorrect      Same gradient, c = 5      134.5         1,408.2       2.22             0.480    0.462
                 share
     Retention   From the incorrect      Same gradient, c = 10     134.5         1,408.2       3.67             0.630    0.462
                 share
          Table S35: The prevalence ratio between the 90th and 10th percentiles of the
          calling score over the review-scope segments when completeness rises with the
          score, κ(z) = exp{γ(z − zmax )} with zmax = 0.055, on the segment population
          matched to the play set (exploratory, not registered); the threshold near 0.68
          (0.77 with spline fits) holds for this anchor only (Section S8.5). At γ = 0 the
          95 % game-cluster interval is [9.79, 14.85] (2,000 resamples); on the fitted curves
          the gradient vanishes near γ = 0.68, whereas the difference of the two logit
          slopes alone (calling 0.91, propensity 0.390) would put it lower; 0.687 is the
          listing slope of all uncalled segments, fitted on CNC and INC together, and
          stands in for the listing slope of non-fouls, which is not observed separately.

          γ                                                    Prevalence ratio, 90th / 10th
                                                               percentile
          0                                                    12.06
          0.2                                                  7.05
          0.38 (extended grid’s largest ratio over the         3.55
          10th–90th percentile range)
          0.5                                                  2.14
          0.59                                                 1.46
          0.687 (the listing slope of all uncalled segments,   0.97
          standing in for that of non-fouls)


rule labels more calls. In exploratory analyses the excess is concentrated in end-game fouling
situations, defined by the game situation and not by any inference of intent, and is no longer
detectable once they are set aside (Section S9.3). The comparison is uninformative about
A3: a calling rate at equal geometric score mixes the propensity to call a true foul with the
prevalence of fouls, so a higher rate can come from more fouling as well as from different
calling, and we claim neither.

S9.1    Two questions, and the order of events
The first registered plan asked what the league’s review can identify about missed fouls. After
its results were known, a second plan used the same proximity segments and features for two
questions that need no league assessment at all — only the play-by-play calls of the full tracked
season, about a million segments. The calling model of Section 5.1 of the main text had
reported that the context features, the close-late indicator among them, add almost nothing
to the discrimination of calls; the follow-up replaces that statement with a targeted estimate
and an interval.
   (A) Late-game calling at equal geometric score. At equal geometric score, are
segments in the last two minutes of close games called at a different rate from other segments?
The popular claim that officials “swallow the whistle” late in close games predicts fewer calls;
other accounts of late-game officiating predict more. The registered test is two-sided, with no
directional hypothesis, and a reading rule fixed in advance: fewer calls late in close games if
the upper bound of the 95 % interval of the odds ratio is below 1, more calls if the lower bound
is above 1, no detectable difference otherwise, with the addition “any difference is smaller than
20 % in odds” when the interval lies inside (0.8, 1.25).
   (B) Screens: the rule text against the floor. How often does a screener move in


                                                   58
a way that the rule text, read through the centroid predicate P4, classifies as illegal; how
often do officials call an offensive foul on such screens; and does the call rate rise with the
screener’s movement? These are estimates with intervals, without a decision rule, and one
directional expectation — a positive slope of the call rate in the screener’s off-path speed —
that is reported whatever its sign.
    The follow-up was registered on the Open Science Framework on 2026-10-01 at 17:25:30
UTC (osf.io/hnzdc), after the registered analyses of the first plan were complete and before
any follow-up analysis was run; the analysis code was frozen before registration, its SHA-256
recorded in the registered text, and it was unchanged when the analyses ran (Appendix A of
the main text records the one reporting deviation). What the authors knew before registering
is disclosed item by item in the registration: all results of the first plan, including the R2
tipping ratio; the unadjusted call rates — 2.03 % of all segments and 2.69 % of the close-late
segments — and the bound of 0.07 per standard deviation on every context coefficient of the
joint calling model; the discrimination of the geometry-only score (0.841); and, for screens,
the total number of offensive fouls called on screeners (661 of 308,011), seen in a dry run
that permuted outcomes within games, but never split by rule status. No estimate at equal
geometric score, no share of rule-illegal screens, no call rate by rule status and no slope had
been computed. The two disclosed call rates nevertheless imply the primary result: they give
an odds ratio of about 1.34 for close-late segments against all segments, and the crude odds
ratio against the registered reference group is 1.351, against the adjusted 1.331 reported below
— a point the registration did not state.

S9.2    Methods
A geometry-only score. The one new derived quantity is a cross-fitted calling score built
from the geometric features alone: the registered calling model without its context features —
L2 -penalised logistic regression, median imputation with missing indicators, standardisation
from the training folds, the penalty chosen by inner five-fold cross-validation — on the same
game folds, so that every contact’s score is out of fold. Its discrimination of play-by-play calls
is 0.841 over the 1,051,505 segments, the same as the geometry-only ablation of Table 3 of the
main text. Its logit, g, is the geometric control in everything that follows.
    Late-game calling (A). Three indicators are defined on every segment: close-late (CL) —
the fourth period or an overtime period, game clock at the window end at most 120 s, and
an absolute score margin of at most 5 at that period’s 2:00 mark, which is the registered
close-late feature; late, not close (LN) — the same clock condition with a margin above 5;
and the review scope W of the first plan. L1 and L2 come from one logistic regression of the
call on a cubic B-spline of g with five degrees of freedom at quantile knots, plus CL and LN,
over all segments, with standard errors cluster-robust by game; L1 is the odds ratio of CL
and L2 that of LN, each against the segments outside the last two minutes at equal g. L3
adds the defence’s penalty status and fouls to give. L4 converts L1 into calls: the sum over
close-late segments of the fitted difference P (called | CL = 1) − P (called | CL = 0), divided by
the number of close-late game-periods; its interval is the same quantity evaluated at the two



                                               59
ends of the L1 interval — a plug-in interval, monotone in the coefficient, not a bootstrap one.
L5 fits the same model with the review-scope indicator in place of CL and LN and feeds the
result into the whole-game extrapolation of Section S7.7: the propensity outside the scope
is eout (z) = min{1, ein (z) pout (g)/pin (g)}, with ein the registered propensity and the calling
ratio between outside and inside estimated at equal geometric score g from the spline model
with the review-scope indicator. Because a ratio estimated at equal g is applied at every
calling score z, the computation needs three assumptions that cannot be tested: equal foul
prevalence at equal geometric score inside and outside the review scope; no false calls; and
context entering the propensity ratio only through g, so that the ratio at equal g holds at
every z; the share of true fouls called and the uncalled fouls per game outside the scope are
recomputed with it, at the estimate and at both ends of the odds-ratio interval, and the size
of the transport is summarised as the mean over the segments outside the review scope of
logit ein (z) − logit eout (z). Registered sensitivity analyses refit L1 with splines of three and
eight degrees of freedom and with the overtime periods excluded. Take fouls are excluded
throughout; a contact with a missing margin at 2:00 is neither CL nor LN, and no team-foul
state was missing.
   Screens (B). A screen is a screen candidate of the data-preparation layer whose screener
and screened defender form a proximity segment with matching offence; the segment with
the smallest closest-approach distance represents the screen. A screen is rule-illegal when the
off-path motion proxy P4 is false — the screener’s speed less its positive component along
the screened defender’s direction of travel, over the 0.3 s before the window end, is at least
1.5 ft/s (Section S3.4); “rule-illegal” names this proxy and is not a ruling on legality — and
the floor call is an offensive foul called on the screener on any segment of that screen. B1
is the share of screens that are rule-illegal; B2 the call rate on rule-illegal and on rule-legal
screens and their ratio; B3 the share of screen calls that are rule-illegal; B4 Cohen’s kappa
between the predicate and the call; all with 95 % percentile intervals from 2,000 game-cluster
bootstrap resamples of per-game counts. B5 is the call rate in bins of the off-path speed and
the logistic slope of the call on the speed capped at 10 ft/s, with game-clustered standard
errors. Registered sensitivity analyses replace the predicate by the plain screener speed (the
screener’s speed regardless of direction, the only variant that does not use P4), restrict to
on-ball screens, split the candidates by kind, and repeat B1 and B2 at the segment thresholds
2.5/3.5 and 3.5/4.5 ft. The frame of B is the candidate set, which recovers about 55 % of
screens the league assessed as illegal against about 85 % of legal ones (Section S4.5): this is
the construction that pitfall 5 warns against, and the B results are therefore descriptions of
the candidate screens and not of screens.
   Interpretation limits, fixed before the results. “Called” is the floor decision, not the
league’s assessment. A difference in L1 can arise from different calling at equal fouling or from
different fouling at equal geometric score — more or less physical defence that the centroid
cannot see, or fouls committed in end-game situations — so L1 is described as a difference
in call rates at equal geometric score and not as an officiating bias. In B, “rule-illegal” is a
centroid proxy for the rule text: it sees neither foot placement nor the upper body, and the
rule’s advantage criterion is not modelled.


                                               60
S9.3    Results A: late-game calling
The registered estimands. The sample is the 1,051,505 segments of the 631 tracked games,
21,358 of them called, with 18,824 close-late segments (507 called) in 258 close-late game-
periods and 27,144 late-not-close segments (Table S36, Figure S7). At equal geometric score, a
close-late contact has 1.331 times the odds of being called of a contact outside the last two
minutes, with a 95 % interval of [1.218, 1.454]; under the registered reading rule this is more
calls. The result does not depend on the spline (1.332 and 1.331 with three and eight degrees
of freedom), survives the exclusion of overtime (1.356 [1.230, 1.495]) and the adjustment for
the team-foul state (L3, 1.283 [1.172, 1.405]), and is not peculiar to close games: late segments
in games that are not close are also called more often at equal geometric score (L2, 1.207
[1.107, 1.315]). In calls, the L1 contrast amounts to 0.45 additional calls per close-late period,
with a plug-in interval of [0.30, 0.61], against 507 calls observed in the 258 periods (L4).

           Table S36: Follow-up, question A: odds ratio of a call at equal geometric
           score, with 95 % game-clustered intervals and the registered reading of L1. The
           reference category is every segment outside the last two minutes.

    Estimand                                             Odds ratio [95 % CI]      Reading
    L1: close-late (primary)                             1.331 [1.218, 1.454]     more calls
                                                                                  (registered
                                                                                  reading)
    L2: late, not close                                  1.207 [1.107, 1.315]     —
    L3: close-late, adjusted for the team-foul state     1.283 [1.172, 1.405]     —
    Sensitivity: spline with 3 degrees of freedom        1.332 [1.219, 1.455]     —
    Sensitivity: spline with 8 degrees of freedom        1.331 [1.218, 1.454]     —
    Sensitivity: overtime excluded                       1.356 [1.230, 1.495]     —
    L5: review scope W of the first plan                 1.283 [1.180, 1.394]     —
    L4: additional calls per close-late period (258      +0.45 [+0.30, +0.61]     —
    periods; 507 observed calls)                         (plug-in)


    What the crude rates already said (exploratory). Against the registered reference
group — every segment that is neither close-late nor late-not-close, with a call rate of 2.01 %
— the crude odds ratios are 1.351 for close-late (2.69 %) and 1.234 for late-not-close (2.46 %),
against the adjusted 1.331 and 1.207; the geometric control therefore changed the estimates by
about 0.02. The two rates disclosed in the registration compare close-late with all segments
(2.69 % against 2.03 %) and imply 1.335. The adjusted contrast of close-late against late-not-
close is 1.103 [0.976, 1.247]: exp(βCL − βLN ) from the registered L1 model itself, with a Wald
interval from the game-clustered covariance of the contrast, equal to the ratio 1.331/1.207; its
crude counterpart is 1.095. Closeness itself adds no detectable difference.
    Where the increase sits: the split by score status (exploratory). The split in
Table S37 was added after the follow-up analyses: it adds the defence’s score status at the
start of the possession to the registered L1 model and interacts the CL and LN indicators with
it, so that each odds ratio compares close-late segments with segments outside the last two
minutes in the same score state. The increase concentrates where the defence trails: there the
odds ratio is 1.718 [1.477, 1.999]; when it leads, 1.127 [1.000, 1.270]; when the score is tied,
1.130 [0.869, 1.469], on far fewer segments. One might conclude from this split that there is

                                                  61
“no swallowing of the whistle” at equal geometric score, on the ground that a leading or tied
defence is not in an end-game fouling situation. That conclusion does not follow: a leading
defence can be in one too — up three late, or with a foul to give — so the split does not isolate
end-game fouling situations, and the ratio for a leading defence does not speak to calling at
equal fouling. The registered reading of L1, “more calls”, stands for the registered population;
this split, added afterwards, does not replace it.

            Table S37: Exploratory (not registered): the close-late odds ratio of Table S36
            split by the defence’s score status at the start of the possession, from the
            registered L1 model with the status and its interactions with the CL and LN
            indicators added; each ratio is relative to segments outside the last two minutes
            in the same status.

   Defence’s score    Close-late odds ratio       Close-late segments     Late-not-close odds ratio
   status             [95 % CI]                   (called)                [95 % CI]
   Leads              1.127 [1.000, 1.270]        8,865 (230)             1.209 [1.087, 1.345]
   Tied               1.130 [0.869, 1.469]        2,208 (43)              1.671 [0.268, 10.424]
   Trails             1.718 [1.477, 1.999]        7,751 (234)             1.185 [1.043, 1.345]


   A stricter filter for end-game fouling situations (exploratory). After the registered
reading of L1 was known, the late segments (period 4 or overtime, clock at most 2:00) in
end-game fouling situations were removed. A late segment is at risk if any of four conditions
holds: the defence trails — the offence’s margin at the start of the possession is positive —
with at most 60 s left; the defence leads by three (the offence’s margin is −3) with at most 24
s left; the defence has at least one foul to give before the contact — team fouls it can still
commit in the period before reaching the penalty — with at most 24 s left; or the defender
is in the backcourt, more than 47 ft from the attacked basket at the window end (a radial
distance, and a conservative proxy for the backcourt). The margins come from the possession
ledger; only late segments can be at risk, and the model is refitted without them; the on-ball
variant additionally keeps only segments in which the ball is within 3 ft of the offensive player.
The fouls to give follow the period’s penalty threshold, in overtime as in the fourth period:
before the last two minutes of an overtime period a team can have up to three, and within
the last two minutes of any period at most one, so the feature takes the value 0 or 1 on late
segments. The filter removes 6,855 of the 18,824 close-late segments and 10,163 of the 27,144
late-not-close segments; because a defence trailing by 6–10 points may be in an end-game
fouling situation well before 1:00, an extended filter, an exploratory sensitivity analysis, counts
a trailing defence at risk within 2:00 for margins of 1–10 points and removes 10,096 close-late
and 13,118 late-not-close segments. Table S38 gives the results. With the end-game fouling
situations set aside, the close-late odds ratio is 1.008 [0.898, 1.130] under the follow-up’s filter,
an interval that excludes neither a 10 % excess nor a 10 % deficit, and 1.071 [0.948, 1.210]
under the extended filter, which excludes a 10 % deficit but not a 20 % excess; the excess of
late segments at margins of 6–10 points falls from 1.463 to 1.140 and 1.167, so it lay mainly in
end-game fouling situations within the last 2:00. Late segments in games that are not close
keep a small excess under both filters (1.110 and 1.112, both intervals excluding 1): calls may
be more frequent late in games for reasons unrelated to the review scope, or the filters may not

                                                   62
remove every end-game fouling situation. Both filters were fixed after the registered reading
was known, so these results are exploratory; they describe a different population and do not
replace the registered reading. The comment wording of the reports identifies almost none of
these plays — among the contact-foul rows of all 410 report games of the season the words
“take”, “stop the clock” and “attempt to foul” appear in none, “intentional” in one CNC and
“away from play” in seven — so only a situation-based filter is possible. The comparison of
calling rates is uninformative about A3, since a calling rate mixes the propensity with the
prevalence of fouls.

           Table S38: Exploratory (not registered): late-game odds ratios with the
           segments in end-game fouling situations removed, under the follow-up’s filter
           (trailing defence within 60 s) and the extended filter (trailing defence within
           2:00 for margins of 1–10 points); 95 % game-clustered intervals.

  Model                                       Close-late OR           Late-not-close OR
  Registered L1 model                         1.331 [1.218, 1.454]    1.207 [1.107, 1.315]
  Late segments in end-game situations        1.008 [0.898, 1.130]    1.110 [1.014, 1.216]
  removed, follow-up’s filter
  Follow-up’s filter, on-ball segments only   0.962 [0.824, 1.123]    1.242 [1.110, 1.391]
  Late segments in end-game situations        1.071 [0.948, 1.210]    1.112 [1.010, 1.225]
  removed, extended filter
  Late-not-close by margin band, 6–10         1.331 [1.218, 1.454]    1.463 [1.277, 1.677] / 1.029
  points / above 10: registered model                                 [0.930, 1.139]
  Late-not-close by margin band, 6–10         1.008 [0.898, 1.130]    1.140 [0.975, 1.333] / 1.089
  points / above 10: follow-up’s filter                               [0.977, 1.213]
  Late-not-close by margin band, 6–10         1.071 [0.948, 1.210]    1.167 [0.966, 1.411] / 1.086
  points / above 10: extended filter                                  [0.973, 1.211]


      L5: a model-implied transport, as an example. Inside the review scope of the
first plan, segments are called with 1.283 [1.180, 1.394] times the odds of segments with an
equal geometric score outside it. Under the three untestable assumptions of Section S9.2 —
equal foul prevalence at equal geometric score inside and outside, no false calls, and context
entering the propensity ratio only through g — that ratio implies a propensity outside the
scope lower than inside: the implied mean shift on the logit scale over the segments outside
the review scope is 0.68, and 0.48 and 0.85 at the two ends of the odds-ratio interval, and
the whole-game extrapolation recomputed with it gives a share of true fouls called outside
the scope of 0.637 [0.590, 0.687] and 18.75 [14.98, 22.79] uncalled true fouls per game outside
the scope, against 0.800 and 8.22 at δ = 0 (Table S39). L5 is a constructive example under
these three assumptions, not an estimate and not a scenario we carry; its numbers are those
registered. It is affected by the same end-game fouling situations as L1 — a trailing team’s
segments in end-game fouling situations raise the call rate inside the scope without any change
in how a given foul is called — and its first two assumptions fail in the direction that inflates
it.




                                                  63
                                       Late-game calling: registered (blue), sensitivity (grey), exploratory (red)

                         L1 close-late (primary)                                                          1.33 [1.22, 1.45]

                              L2 late, not close                                                          1.21 [1.11, 1.31]

         L3 close-late, team-foul state adjusted                                                          1.28 [1.17, 1.41]

              L5 review scope of the first stage                                                          1.28 [1.18, 1.39]


                          close-late, spline 3 df                                                         1.33 [1.22, 1.46]

                          close-late, spline 8 df                                                         1.33 [1.22, 1.45]

                  close-late, overtime excluded                                                           1.36 [1.23, 1.49]


                      close-late, defence leads                                                           1.13 [1.00, 1.27]

                                 close-late, tied                                                         1.13 [0.87, 1.47]

                       close-late, defence trails                                                         1.72 [1.48, 2.00]

close-late, end-game fouling situations removed                                                           1.01 [0.90, 1.13]

                   same, on-ball segments only                                                            0.96 [0.82, 1.12]

       same, 2:00 window for a trailing defence                                                           1.07 [0.95, 1.21]

                                                      0.8     1.0      1.2   1.4     1.6     1.8    2.0
                                                         odds ratio of a call at equal geometric score
                                                    (95 % interval clustered by game; shaded: 0.8 to 1.25)


            Figure S7: Late-game calling at equal geometric score. Odds ratio of a call at
            equal geometric score for segments in the last two minutes, against segments
            outside them, with 95 % intervals clustered by game. Blue: registered estimands
            L1, L2, L3 and L5 (labelled A1–A5 in the registered documents); grey: registered
            sensitivity analyses; red: exploratory analyses added after registration — the
            split by the defence’s score status at the start of the possession, shown for
            completeness only, since its premise does not isolate end-game fouling situations,
            and the stricter end-game-situation filter, with and without the restriction to
            on-ball segments, and with the trailing-defence window extended to 2:00 (1.07
            [0.95, 1.21]). The vertical line marks 1 and the shaded band the (0.8, 1.25)
            range of the registered reading rule.


            Table S39: L5 (additional analysis): the whole-game extrapolation recomputed
            with the transport implied by the review-scope odds ratio, under equal foul
            prevalence at equal geometric score, no false calls, and context entering the
            propensity ratio only through g (the ratio at equal g applied at every z). A
            constructive example under these three assumptions, subject to the same end-
            game-situation contamination as L1.

 Scenario                               Implied mean           Share of true fouls          Uncalled true fouls
                                        shift of logit e       called outside the           per game outside the
                                        over segments          scope                        scope
                                        outside the
                                        scope
 First plan, δ = 0 (reference)          0                      0.800                        8.22
 L5 at the estimate                     +0.68                  0.637                        18.75
 L5 at the lower end of its             +0.48                  0.687                        14.98
 interval
 L5 at the upper end of its             +0.85                  0.590                        22.79
 interval



                                                              64
S9.4    Results B: screens (a description of the candidate screens)
B is the secondary question of the follow-up, and two things say how to read it: its frame is
the candidate set (Section S9.2), and its first number is about the predicate. Of the 308,011
candidate screens with a computable predicate (3,919 were excluded for a missing screener or
defender velocity), 74.54 % [74.35 %, 74.71 %] are rule-illegal by the centroid predicate (B1,
Table S40). That three screens in four are flagged is a statement about the predicate before it is
one about the screens: it reads the rule’s prohibition on moving into the opponent through one
velocity component of a centroid, sees neither feet nor lean, and does not model the advantage
the rule requires the movement to confer, so a large share of ordinary screening motion passes
its threshold. Every B result is a statement about calls relative to that proxy, on the candidate
screens. The candidate screens are the data-preparation layer’s screen candidates, with or
without contact between the screener and the defender — slips and screens the defender goes
under among them — so the predicate flags as rule-illegal many screens on which the rule’s
prohibition is moot.
   Within that reading, three things hold. Calls on screeners are very rare: 661 offensive fouls
were called on 308,011 candidate screens, 0.24 % [0.22 %, 0.26 %] of the rule-illegal ones and
0.15 % [0.13 %, 0.18 %] of the rule-legal ones, a ratio of 1.54 [1.27, 1.92] (B2); 81.8 % [78.9 %,
84.9 %] of the calls fall on rule-illegal screens (B3), which is what a 74.5 % base rate and a
ratio of 1.5 produce; and the agreement between the predicate and the floor is nil, Cohen’s
kappa 0.000 [0.000, 0.001] (B4), because almost every screen, legal or illegal by the proxy, goes
uncalled. The call rate rises with the screener’s movement, slightly: from about 0.14 % below
1 ft/s of off-path speed to 0.18 % at 1–1.5 ft/s and 0.22–0.24 % from 1.5 ft/s upward, with
no further rise beyond (Table S41, Figure S8), and the registered logistic slope is +0.051 per
ft/s, 95 % interval [+0.019, +0.082], p = 0.0015, in the registered direction (B5); the slope is a
statement that the rate increases on average, and the fitted logistic line is not a description of
the step-like shape of the binned rates.

           Table S40: Follow-up, question B: the rule-text predicate for screens against the
           floor call on the candidate screens, with 95 % game-cluster bootstrap intervals
           (2,000 resamples). “Rule-illegal” is the centroid proxy P4.

    Estimand                                                   Estimate [95 % CI]
    B1: share of candidate screens rule-illegal                74.54 % [74.35 %, 74.71 %]
    B2: call rate on rule-illegal screens                      0.24 % [0.22 %, 0.26 %] (one call per
                                                               424 screens)
    B2: call rate on rule-legal screens                        0.15 % [0.13 %, 0.18 %]
    B2: ratio of the two rates                                 1.54 [1.27, 1.92]
    B3: share of screen calls that are rule-illegal            81.8 % [78.9 %, 84.9 %]
    B4: Cohen’s kappa, predicate against call                  0.000 [0.000, 0.001]
    B5: slope of the log-odds of a call per ft/s of off-path   +0.051 [+0.019, +0.082], p = 0.0015
    speed (capped at 10 ft/s)


   The registered sensitivity analyses move the proxy and not the description (Table S42).
With the plain screener speed in place of the off-path speed — the screener’s speed regardless
of direction, the first plan’s original definition, which the rule text contradicts, and the only


                                                   65
                                                       Table S41: B5: call rate on candidate screens by the screener’s off-path speed.

                                                                      Off-direction speed (ft/s)               Screens          Call rate
                                                                      [0, 0.5)                                 23,968           0.14 %
                                                                      [0.5, 1)                                 26,693           0.14 %
                                                                      [1, 1.5)                                 27,756           0.18 %
                                                                      [1.5, 2)                                 28,847           0.24 %
                                                                      [2, 3)                                   55,637           0.22 %
                                                                      [3, 5)                                   82,515           0.24 %
                                                                      ≥5                                       62,595           0.24 %

                                                                                                                                 Rule-illegal vs rule-legal screens
                                                    Call rate by screener speed (308,011 screens)                                         (centroid proxy)
                                            0.35          registered logistic fit (mean per bin)              primary
offensive foul called on the screener (%)




                                                          observed (95 % game-cluster bootstrap)         (75 % illegal)
                                            0.30

                                                                                                           plain speed
                                            0.25                                                         (90 % illegal)


                                            0.20
                                                                                                           on-ball only
                                                                                                         (78 % illegal)
                                            0.15

                                                                                                         contact 2.5 ft
                                            0.10                                                         (74 % illegal)


                                            0.05                                                                                                           rule-illegal
                                                                          rule threshold                 contact 3.5 ft
                                                                          1.5 ft/s                       (75 % illegal)                                    rule-legal
                                            0.00
                                                   <0.5   0.5–1   1–1.5   1.5–2    2–3     3–5   ≥5                       0.0      0.1      0.2    0.3      0.4       0.5
                                                    screener speed off the screened defender's path                        offensive foul called on the screener (%)
                                                   (ft/s, mean over the 0.3 s before the window end)                        95 % game-cluster bootstrap interval


                                                       Figure S8: Offensive fouls called on the screener, on the candidate screens.
                                                       Left: call rate by the screener’s speed off the screened defender’s path (mean
                                                       over the 0.3 s before the window end), 308,011 candidate screens, with 95 %
                                                       game-cluster bootstrap intervals; dotted line: the registered threshold of the
                                                       rule proxy. The dashed line is the registered B5 logistic fit of the call on the
                                                       capped speed, shown as its mean fitted rate per bin; it is read as an increase on
                                                       average and not as the shape of a dose–response. Right: call rates for screens
                                                       that the centroid proxy classifies as illegal and legal, for the registered definition
                                                       and its sensitivity variants (share classified illegal in brackets).


row of Table S42 that does not use P4 — 90.1 % of screens are rule-illegal and the rule-legal
call rate falls to 0.08 %, the expected behaviour of a proxy that classifies the permitted
same-direction movement as illegal. On on-ball screens alone (106,656 screens, 445 calls) the
call rates roughly double, 0.45 % against 0.32 %, and the share rule-illegal is 77.8 %; the
set candidates (278,037 screens, 615 calls) reproduce the primary figures; and the segment
thresholds 2.5/3.5 and 3.5/4.5 ft give 74.1 % and 74.8 % rule-illegal with the same rate ratio.
The moving-screen candidates (29,974 screens, 46 calls, 7 of them on rule-legal screens) give a
wide interval for the rule-legal rate and are not interpreted.
                                            Read with the first plan, B says, from the play-by-play alone, with a permissive proxy and
on a frame that under-samples the illegal form of the action, that calling on candidate screens


                                                                                                    66
            Table S42: Registered sensitivity analyses for B1, B2 and B4 (95 % game-
            cluster bootstrap intervals). Every row except the plain-speed row uses the
            stored P4 and off-path speed of the first plan’s feature table.

  Variant                    B1: share          B2: call rate,    B2: call rate,    B4: Cohen’s
                             rule-illegal       rule-illegal      rule-legal        kappa
  Plain screener speed,      90.08 % [89.96,    0.23 % [0.21,     0.08 % [0.05,     0.000 [0.000,
  direction ignored (the     90.20]             0.25]             0.12]             0.000]
  original definition; not
  P4)
  On-ball screens only       77.78 % [77.51,    0.45 % [0.40,     0.32 % [0.25,     0.001 [0.000,
                             78.05]             0.49]             0.40]             0.001]
  Set candidates only        72.66 % [72.47,    0.25 % [0.23,     0.15 % [0.12,     0.001 [0.000,
                             72.86]             0.27]             0.18]             0.001]
 Moving candidates only      91.96 % [91.65,    0.14 % [0.10,     0.29 % [0.08,     −0.000
 (not interpreted)           92.26]             0.19]             0.55]             [−0.001,
                                                                                    0.000]
  Segment thresholds         74.07 % [73.86,    0.27 % [0.24,     0.17 % [0.14,     0.001 [0.000,
  2.5/3.5 ft                 74.27]             0.29]             0.20]             0.001]
  Segment thresholds         74.81 % [74.63,    0.21 % [0.20,     0.14 % [0.11,     0.000 [0.000,
  3.5/4.5 ft                 74.98]             0.23]             0.16]             0.001]


rises only slightly with the screener’s movement and that the predicate as computable here
cannot serve as a standard for it. It does not bear on the foul-type contrast of Section 5.6 of
the main text, which concerns the league’s listed true fouls and not the candidate screens.


S10      Exploratory checks, by theme
None of the analyses of this section was registered; all were run after the registered results
were known, and none changes a registered number or its registered reading.

S10.1       Counts and units
Play level: report counts. With every call listed, the share of true-foul plays called at
completeness κ is a count over the report rows of the intersection games, CC/(CC + INC/κ)
(Table S43; game-cluster intervals from 2,000 resamples). It needs no tracking, no model
and no linkage; at κ = 1 it is an upper bound whatever the completeness, attained under
A1. The two rows for a later standard come from the conditional scenario below: there
κ = (INCi /CCi )/(INCl /CCl ) is computed from the intersection games and the later games
together, both resampled (1,000 resamples), and the share equals the later reports’ called share;
the scenario needs the same propensity and grading standard in both periods and a complete
later listing. The prevalence and the false-call rate are not formed at this level, because the
report rows have no segment denominator.
   A conditional scenario: if calling and grading did not change. The later reports of
2015-16 list more missed calls per correct call than the October–January ones (Section 6 of the
main text). Take the reports of February to April as the standard. With one grading standard,
the listed misses per correct call in period t are INCt /CCt = κt (1 − et )/et , so if the propensity


                                                 67
          Table S43: Play level: the share of true-foul plays called, by completeness
          (report rows of the intersection games, contact fouls, take fouls removed: CC
          591, INC 170); 95 % game-cluster intervals, with κ fixed except in the two rows
          for a later standard, where κ is estimated and the later games are resampled
          too (1,000 resamples; February–April: 162 games, CC 459, INC 221; March: 65
          games, CC 166, INC 109); elsewhere 2,000 resamples. The missed true fouls
          per game are the listed missed calls over κ in the 223 games (false calls set to
          zero by the league’s grading); under complete listing they are the listed 170

   Completeness κ                            Share called, CC / (CC      Missed true fouls per
                                             + INC/κ)                    game
   1.0                                       0.777 [0.744, 0.806]        0.762 [0.637, 0.897]
   0.9                                       0.758 [0.724, 0.789]        0.847 [0.708, 0.997]
   0.8                                       0.736 [0.699, 0.769]        0.953 [0.796, 1.121]
   0.7                                       0.709 [0.671, 0.744]        1.089 [0.910, 1.281]
   0.6                                       0.676 [0.636, 0.714]        1.271 [1.061, 1.495]
   0.597 [0.447, 0.765] (February–April      0.675 [0.632, 0.713]        —
   standard; conditional scenario)
   0.438 [0.321, 0.625] (March standard;     0.604 [0.542, 0.673]        —
   conditional scenario)
   0.4                                       0.582 [0.538, 0.625]        —
   0.3                                       0.511 [0.466, 0.555]        —


is the same in both periods, the completeness of the intersection listing relative to the later
one is κ = (INCi /CCi )/(INCl /CCl ). Computed on the 223 intersection games (591 CC, 170
INC) and the 162 later games (459 CC, 221 INC), it is 0.597 [0.447, 0.765]. Put into the
play-level share, the bound reduces to the later reports’ own called share, CCl /(CCl + INCl )
= 0.675 [0.632, 0.713], with both sets of games resampled; against March alone (65 games; 166
CC, 109 INC) κ is 0.438 [0.321, 0.625] and the bound 0.604 [0.542, 0.673]. The scenario says:
if the two periods shared the propensity to call and the grading standard, the earlier share
called could not exceed the share called in the later reports. It rests on three premises: (1) the
same propensity et in both periods; (2) the same grading standard, so that YL means the same
thing in both; and (3) a complete later listing. The inequality needs (1) and (2) alone, since
the later listing’s completeness is at most 1; (3) is needed to read 0.597 as the completeness of
the October–January listing itself rather than relative to the later one. Correct calls per game
without a trend do not establish the first, since the number and mix of fouls may change; if
the grading standard tightened, the two periods do not share an outcome, and the later counts
cannot regrade the earlier plays. None of the three can be checked with these data, so the
scenario is conditional and not a further bound on the October–January share. It concerns the
overall level of completeness, not its value at each score: an overall relative completeness of
0.438 does not imply a completeness of at least 0.44 at every score, which the pointwise-floor
scenario of Section 5.4 of the main text assumes.
   Take fouls. Take fouls are removed by three rules. At the play level (Table 1 of the main
text, the count bound), report rows typed as take fouls by the report text are removed (381
rows); since a take foul is a call, this removes calls almost only (376 CC, 2 CNC, 0 IC, 2
INC and 1 unassessed; Table S5). At the segment level (the calling model and every segment
population), segments whose play-by-play foul is tagged as a take foul are removed (657 in


                                                68
the season). Among the analysed records, the 12 linked to such a segment are excluded at
analysis time (A4). No registered analysis removes other end-game fouling situations. The
text-based removal also drops two missed calls that the reports describe as take-foul attempts,
and two correct non-calls; uncalled contacts in end-game fouling situations that the report
text does not type as take fouls stay among the missed calls.
   The count bound in other populations (exploratory). With the follow-up’s end-game filter
applied to the linked segment, the bound is 0.777 [0.743, 0.813] (475 CC, 136 INC; unlinked
rows kept), and 0.799 if the unlinked rows are dropped; with a role-free version from the
play-by-play score at the report clock (fouling team trailing with at most 60 s left, or leading
by exactly 3 with at most 24 s), it is 0.792 [0.759, 0.825] (465 / 122). Across these populations
the bound runs from 0.777 to 0.799. Each describes a different population, not a further value
of the bound of Section 3 of the main text.
   Segment level: estimates under A1 and the linkage rule, on a population
matched to the play set. Each of the 24,513 review-scope segments is classified once
(Table S44). Records of any kind count — analysed, pilot, unusable, linked to a take foul —
and a segment carrying two records takes the first. The called segments number 628 (2.6 %) by
the play-by-play label; the level computations count 617 (2.5 %). The level computations take
a segment’s call status from its first analysed record and from the play-by-play otherwise; on 11
play-by-play-called segments that record is a non-call of an earlier contact of the same pair, so
they count as uncalled. Table S44 classifies by the first record of any status (14 such segments,
3 of whose first analysed record is a correct call), and Table S51 by any call record (every
called segment with a record carries one); no segment uncalled by the play-by-play carries a
CC or IC record. With the play-by-play label for every segment and a contradicting record
treated as unlinked, the slope is 0.390 [0.244, 0.563] (0.390 [0.255, 0.580] with the registered
labels in the same run of 300 resamples), the share called at (0, 1) 0.792 [0.760, 0.824] (0.791
[0.749, 0.828]), 0.762 weighted for retention (0.761), and the segment-level main test 0.470
on 105 / 1,064 segments (0.468 on 105 / 1,075). Another 25 linked segments lie outside the
scope or at take fouls. Of the 170 listed missed calls, 119 are the first record of an uncalled
review-scope segment and 45 link to no segment (Section S10.2); the other 6 link to segments
of the matched scope, 4 to uncalled segments whose first record is a correct non-call and 2 to
called segments, and none lies outside the scope. The 123 called segments without a record
all correspond to listed plays: 117 are listed as correct calls that the reports’ text types as
take fouls — end-game fouling situations, at a median clock of 15.8 s — without a take tag in
the play-by-play; 3 are listed as other fouls (clear path, away from play); 2 are listed without
an assessment; and 1 is matched to another play-by-play event at the same clock. None is a
call the reports omit. For the segment-level levels the 120 segments listed as take or other
fouls are removed, so that the population (24,393 segments) matches the contact-foul play
set, the unlinked plays are added back on both sides as plays with a segment of their own
(Table S45), and called segments are split between true fouls and false calls by the incorrect
share of the recorded calls, 37/491 = 0.075 [0.055, 0.100]. Linkage loses missed calls more
often than calls (45 of 170 against 124 of 591), so the first column of Table S45 leans high; the
second is the segment-level estimate, close to the play-level 0.777, which needs no linkage and


                                               69
remains the reference value. The identity ηW = E[eW (Z) | YL = 1, W ] holds within one unit,
so the play-level, segment-level and model-based values weight the true fouls differently and
need not agree.

          Table S44: One classification of the 24,513 review-scope segments by call
          status and linked record.

                   Segment class                                            Count
                   Called, correct-call record                              454
                   Called, incorrect-call record                            37
                   Called, record of a non-call                             14
                   Called, no record (all listed: 117 take fouls, 3 other   123
                   fouls, 2 unassessed, 1 matched to another event)
                   Uncalled, missed-call record                             119
                   Uncalled, correct-non-call record                        1,097
                   Uncalled, no record                                      22,669
                   Missed-call report rows linked to no segment             45




                                                 70
        Table S45: Segment level on the segment population matched to the contact-
        foul play set (the 120 segments listed as take or other fouls removed; 24,393
        segments), in four panels. Panel A, counts under A1: on linked plays alone,
        and with the unlinked plays of both kinds added back (124 CC, 9 IC, 45 INC
        of the 223 intersection games, each as a play with a segment of its own); the
        counts N , C, F and M are defined below the table. The calls added back are
        those not linked to a review-scope segment: the 113 CC and 8 IC linked to no
        segment, and 11 CC and 1 IC linked to a segment outside the matched scope.
        95 % game-cluster intervals, 300 resamples. Panel B, the propensity model
        weighted for retention: the play-by-play call label (the 11 records contradicting
        it unlinked); share of true fouls called, uncalled true fouls per game (222 games)
        and the propensity slope; 95 % game-cluster intervals from 2,000 resamples,
        seed 20261105; the last row is a point estimate. Intervals hold the retention
        weights at their full-sample values; re-estimating the weights in each resample
        gives 0.784 [0.747, 0.817] and 0.63 [0.51, 0.76] missed per game (same resamples).
        The first row is the level on linked segments of the main text (Section 4.2),
        0.7845. It is a different quantity from Panel A’s count under A1, 0.7836: the two
        differ in population, in the misses counted and in the estimator, and coincide
        only when rounded to three decimals. Panel C, the in-frame retention weights,
        counted in segments of this population. Denominator: the segments carrying a
        linked record of the class of any status (analysed, pilot, unusable or linked to
        a take foul; records contradicting the segment’s call status not counted), plus
        the in-frame candidate segments of unlinked plays of the class (Section S10.2).
        Numerator: the segments labelled by an analysed record of the class. Plays
        outside the frame enter neither count. The weights over all report rows (report
        rows over analysed records) are CC 1.328, IC 1.270, INC 1.560, CNC 1.340.
        Panel D, from the play count to the segment levels, in point values: each row
        changes one thing. Of the 170 listed missed calls, 119 are the first record of an
        uncalled matched segment, 45 link to no segment, 4 are a second record on an
        uncalled segment whose first record is a correct non-call, and 2 link to a called
        segment (both pilot records); none links to a take-foul segment or outside the
        review scope.

Panel A: counts under A1                    Linked plays only           Unlinked plays of both
                                                                        kinds added back

Segments N                                  24,393                      24,571
True fouls called C                         469.7                       593.7
False calls F                               38.3                        47.3
Listed missed calls M , linked + unlinked   119 + 0                     119 + 45
Share of true fouls called                  0.798 [0.764, 0.831]        0.784 [0.749, 0.815]
Prevalence per segment                      0.024 [0.022, 0.026]        0.031 [0.028, 0.033]
False-call rate per non-foul segment        0.0016 [0.0011, 0.0021]     0.0020 [0.0015, 0.0026]
Lower bound on the share called (every      0.019 [0.018, 0.021]        0.024 [0.022, 0.026]
uncalled segment a foul)
Panel B: the propensity model,              Share of true fouls         Uncalled true fouls
weighted for retention                      called [95 %]               per game; propensity
                                                                        slope [95 %]
In-frame retention weights (level on        0.784 [0.745, 0.820]        0.628 [0.497, 0.769];
linked segments)                                                        0.389 [0.234, 0.558]
Weights over all report rows (needs the     0.779 [0.739, 0.815]        0.649 [0.514, 0.795];
plays outside the frame carried into it)                                0.389 [0.235, 0.558]
Unweighted                                  0.805 [0.769, 0.838]        0.553 [0.438, 0.678];
                                                                        0.390 [0.235, 0.559]


                                               71
   Panel A: counts under A1                 Linked plays only        Unlinked plays of both
                                                                     kinds added back

   In-frame weights without the 5 INC and   0.791                    —
   45 CNC in-frame candidate segments
   Panel C: in-frame retention weights      Denominator /            Weight
                                            numerator
                                            (segments)
   CC                                       467 / 435                1.074
   IC                                       38 / 36                  1.056
   INC                                      (123 + 5) / 105          1.219
   CNC                                      (1,098 + 45) / 1,064     1.074
   Panel D: from the play count to the      Share of true fouls      What changes
   segment levels                           called
   Play count, CC/(CC + INC) = 591/761      0.7766                   —
   Segments under A1, every listed row      0.7766                   Identical by construction
   counted once (all 170 INC, all 591 CC)
   Panel A’s formula for C with M = 170:    0.7774                  C imputes the 17 called
   593.7/763.7                                                      segments without a
                                                                    correct or incorrect first
                                                                    record as 92.5 % correct
   Panel A as printed, M = 164:             0.7836                  The 6 listed missed calls
   593.7/757.7                                                      that are not the first
                                                                    record of an uncalled
                                                                    segment are dropped
   In-frame counts: 467/(467 + 128)         0.7849                  Plays outside the
                                                                    detected frame are
                                                                    dropped: 124 of 591 CC
                                                                    (21.0 %), 42 of 170 INC
                                                                    (24.7 %)
   The model with in-frame weights (Panel   0.7845 [0.745, 0.820]   The propensity
   B, first row)                                                    integrated over the
                                                                    segments


   The counts of Table S45. With 508 called segments in the matched population and the
incorrect share 37/491 of the called segments with a call record, C = 508 (1 − 37/491) + CCu
and F = 508 × 37/491 + ICu , with CCu and ICu the unlinked calls added back (124 and 9);
M is the 119 listed misses that are the first record of a segment (first-record rule) plus the
45 unlinked ones added back; N is the matched segments plus all the plays added back. The
share called is C/(C + M ). The second column is an augmented population, in which each
unlinked play counts as a segment of its own; it is not the detected frame. The false-call rate
is F/(N − C − Mκ ), where Mκ = (119 + 45)/κ applies completeness κ to all 164 listed misses:
0.0020 at κ = 1 and 0.3, 0.0021 at 0.1 and 0.0062 at 0.01. Applying κ to the 119 linked misses
alone, Mκ = 119/κ + 45, would give 0.0039 at 0.01.
   False calls. Of the 638 called plays of the reports, 47 (7.4 %) are incorrect. Spread
over the non-foul segments, the false calls give a rate that changes little with completeness


                                              72
— 0.0020–0.0021 for κ ≥ 0.1 and 0.0062 at κ = 0.01 — so the registered false-call rates of
0.01–0.05 are excluded for any completeness of at least 0.01. The score dependence of the
incorrect share is fitted on the 36 incorrect and 435 correct calls with a linked review-scope
segment: a logistic slope of 0.10, with point values of 5.5 % at the 10th percentile of the calling
score over all review-scope segments and 7.4 % at the 90th, without an interval — the second
value coincides with the overall share — and 5.8 % and 7.7 % at the percentiles of the matched
population.
    The ways of counting the levels. Table S46 sets the play-level count, the segment-level
estimates and the registered model side by side, for the league’s assessment YL (Panel A) and,
under the grading-error envelope of Section S1.5, for the rule Y ∗ (Panel B). The play-level
0.777 needs no linkage and is the reference value of the main text. The registered model
value lies above it for two reasons: the analysed records under-list misses (Section S10.2), and
the model spreads the propensity over the 617 called segments of the scope rather than over
the listed plays. Weighted for retention, so that the weighted records reproduce the report
counts by assessment, the share is 0.763 [0.724, 0.804]; weighted for the pilot draw and the
linkage rates by assessment and play type, 0.756. With the 120 calls that the reports list as
take or other fouls removed from the segment population, the model gives 0.805 [0.766, 0.833]
unweighted, against 0.791 on all segments in the same run, and 0.779 [0.740, 0.811] weighted
for retention with the play-by-play label. With 2,000 resamples the last two are 0.805 [0.769,
0.838] and 0.779 [0.739, 0.815]. The weights of the last value are report rows over analysed
records for all report rows, so they correct the propensity with losses from outside the detected
frame while the population stays in it; like the label rates over all report rows in Section S8.4,
this is a scenario that needs the out-of-frame plays transported into the frame, not an estimate
on the same population. A constant false-call rate at the mean rates the listed calls imply
(0.0021–0.0041) gives 0.801–0.811 at κ = 1 (Table S48), and setting aside the end-game fouling
situations changes the population (0.811 and 0.823; Section S10.5).
    The levels at a glance. The main text reports the play-level count 0.777 as its level;
it adds one segment-level value on linked segments and keeps the registered value as the
registered record:
• linked segments: 0.784 [0.745, 0.820], with 0.628 [0.497, 0.769] uncalled true fouls per
   game and a propensity slope of 0.389 [0.234, 0.558] (Table S45, Panel B). Its population is
   the 24,393 review-scope segments matched to the report plays (the segments linked to the
   120 take and other-foul calls removed), a detected frame and not the population of listed
   plays behind the count bound; its label the play-by-play call label (the 11 contradicting
   records unlinked); and the propensity is weighted for retention within that frame (Table S45,
   Panel C), so that the weights and the population refer to the same plays. The pilot draw,
   unusable windows and failed links inside the frame count as losses; plays outside the frame
   do not. It lies above 0.777 because the frame loses more of the listed missed calls than of
   the correct calls (Table S45, Panel D);
• registered record: 0.791 [0.749, 0.825]. The same computation on the 24,522 segments of
   the bounds analysis (the 24,513 review-scope segments and 9 linked segments just outside
   by their own clock), unweighted.


                                                73
   The other values differ from these in one respect each: - population: 0.805 [0.769, 0.838],
the population of the linked-segment level unweighted; - weights: 0.791, the in-frame weights
without the 5 INC and 45 CNC in-frame candidate segments, which are nearest-segment matches
not checked against video, so that 0.784–0.791 is the range between the two treatments of
failed links inside the frame; 0.779 [0.739, 0.815], with 0.65 [0.51, 0.80] uncalled true fouls
per game (Table S45, Panel B), the same population weighted by retention over all report
rows (CC 1.328, IC 1.270, INC 1.560, CNC 1.340; the pilot draw, random within assessment,
included with linkage and usability), which needs the out-of-frame plays transported into the
frame; 0.763 [0.724, 0.804], all segments weighted for retention; 0.756, all segments weighted
for the pilot draw and the linkage rates by assessment and play type; - label and unit: 0.784
on the augmented segments (Table S45, Panel A, 0.7836, a count under A1; it coincides with
the linked-segment level, 0.7845, only when rounded) and 0.798 on the linked segments alone,
under complete listing and the linkage rule; 0.789, the selection model’s fit on the label of
Table 4 (the first linked record of any status); 0.790, the fit with false calls anchored on the
listed calls at κ = 1.
   The linked-segment level, the registered record and the unweighted, label and linked-only
variants lie above the play-level count 0.777, and 0.779 at it; the two values weighted over all
segments for retention or linkage, 0.763 and 0.756, lie below it. The count itself, with the 3
unassessed contact-foul rows that carry a play-by-play foul by the named player within 3 s
counted as correct calls, is 0.777 [0.745, 0.807] with the 2,000 draws of [0.744, 0.806]; an earlier
run of 300 resamples gave [0.743, 0.812].
   The registered envelope (archived registered record). At (f, κ) = (0, 1) the
registered share is 0.791 [0.749, 0.825] and the number of uncalled true fouls per game
inside the scope 0.733 [0.598, 0.920], with registered envelopes over f ∈ {0, 0.01, . . . , 0.05}
and κ ∈ {0.6, . . . , 1} of [0.695, 0.886] and [0.090, 1.219] (Table S47, Figure S9). On the
review-scope units the mean recalibrated calling probability is 0.025, so the registered formula
π = (PW (D | z) − f )/(e(z) − f ) clips π to zero for 0.9 % of segments at f = 0.002, 36 % at
f = 0.01, 67 % at f = 0.02 and 88 % at f = 0.05; the upper end of the registered envelope
of the share, 0.886, and the lower ends of the uncalled-fouls envelopes therefore come from
infeasible values. The envelope is reported as registered and archived as the registration record
(Appendix A of the main text); the main text reports the range on the population of the
count bound in its place (Section 3) and archives the anchored range of Table S49 at m = 1 in
Appendix A.
   False calls anchored on the listed calls: a grading-error sensitivity. The rate the
listed calls imply is far smaller than the registered grid: the incorrect calls are 36 of the 471
listed calls (1 − PPV = 36/471), and spread over the non-foul segments of the scope this
corresponds to a mean f of 0.0021 (median 0.0010). The exploratory envelope anchors f on
the listed calls and allows the incorrect calls to be under-listed by a factor m ∈ {1.0, 1.5, 2.0},
with κ ∈ {0.6, 0.7, 0.8, 0.9, 1.0} (Table S49); the range of point estimates is reported with the
union of the 95 % intervals over the grid, because the calibrated simulation found a point-only
feasible envelope to cover the truth in only 56 % of replications (Section S5.3). The envelope
spreads the false calls over segments in proportion to P (call | z) (1 − PPV(z)) and, since m > 1


                                                74
            Table S46: Review-scope levels, in two panels (exploratory except the registered
            model). Panel A, the league’s assessment YL : plays are report rows, and
            the share called is an upper bound whatever the completeness; segments are
            estimates under A1 and the linkage rule, on the segment population matched to
            the contact-foul play set, with the unlinked plays of both kinds added back; the
            registered model is evaluated at (f, κ) = (0, 1) with 500 resamples. Panel B, rule
            truth Y ∗ : the grading-error envelope of Section S1.5, in which m ∈ {1, 1.5, 2}
            reclassifies (m − 1)·IC calls graded correct as false calls by the rule (false calls
            spread in proportion to the calling probability and the incorrect share at that
            score, correct calls down-weighted in the propensity fit by the expected share of
            rule false calls); every other direction of grading error is set to zero — listed
            misses that are not fouls by the rule (ε = 0) and fouls by the rule on inconclusive
            video graded correct non-calls — so the bound of Panel A holds for YL and not
            unconditionally for Y ∗ . Point estimates and union of the 95 % intervals over
            the registered grid of κ; Panel B, last column, κ below the grid’s floor. The
            retention-weighted, filtered and constant-false-call variants of the share are in
            Section S10.1.

 Panel A: the league’s assessment YL        Counts: plays (bound); segments        Registered model at
                                            (estimate under A1) [95 % CI]          (f, κ) = (0, 1) [95 % CI]
 Share of true fouls (YL ) called inside    Plays 0.777 [0.744, 0.806]; segments   0.791 [0.749, 0.825]
 the review scope (bounded above)           0.784 [0.749, 0.815]
 Uncalled true fouls (YL ) per game         Plays 0.76 (listed missed calls per    0.733 [0.598, 0.920]
 inside the review scope (bounded           game)
 below)
 Prevalence of true fouls (YL ) among       Segments 0.031 [0.028, 0.033]          0.032 [0.030, 0.034]
 review-scope segments (bounded
 below)
 False-call rate per non-foul segment       Segments 0.0020 [0.0015, 0.0026];      0 (assumed)
                                            0.0020–0.0021 for any κ ≥ 0.1
 Panel B: rule truth Y ∗ ,                  κ ∈ [0.6, 1]: point estimates          κ = 0.5 / 0.4 / 0.3 (union
 grading-error envelope                     (union of 95 % intervals)              of 95 % intervals over the
                                                                                   three)
 Share of true fouls (Y ∗ ) called inside   0.675–0.790 (0.619–0.818)              0.634–0.654 / 0.582–0.602 /
 the review scope                                                                  0.511–0.532 (0.448–0.692)
 Uncalled true fouls (Y ∗ ) per game        0.681–1.134 (0.575–1.407)              1.359–1.360 / 1.697–1.698 /
 inside the review scope                                                           2.260 (1.146–2.804)
 Prevalence of true fouls (Y ∗ ) among      0.028–0.034                            0.034–0.036 / 0.037–0.039 /
 review-scope segments                                                             0.042–0.044
 Rule false calls per non-foul segment      0.0021–0.0041                          0.0021–0.0042



makes (m − 1)·IC of the plays graded correct calls false calls by the rule, down-weights each
listed correct call in the propensity fit by the expected share of rule false calls at its score,
1 − (m − 1)(1 − PPV)/PPV. At fixed κ, m then lowers the share called — by 0.014 at m = 2
and κ = 1 (0.790, 0.783 and 0.776 for m = 1, 1.5 and 2) — and leaves the missed fouls per
game essentially unchanged (within 0.001) (0.682 at κ = 1); the maximum over the grid, 0.790,
almost coincides with the registered 0.791. As counts, the share at κ = 1 is 0.777, 0.769 and
0.762 for m = 1, 1.5 and 2, (CC − (m − 1) IC)/(CC − (m − 1) IC + INC/κ), with the missed
calls per game, INC/κ/223, independent of m. Under the registered parametrisation with a
constant rate f the share called rises with f (Table S48); that parametrisation is inconsistent
with the incorrect share along the score — on all review-scope segments it would make about
four in ten calls at the 10th percentile false, against 5.5 % — and is shown for comparison only.




                                                          75
           Table S47: Archive of the registered record: the registered envelopes of the
           review-scope levels over f ∈ {0, 0.01, . . . , 0.05} and κ ∈ {0.6, . . . , 1}, reported
           as registered; their upper parts rest on false-call rates of 0.01–0.05, which are
           incompatible with the counts for any completeness of at least 0.01.

     Quantity                                                   Registered point                       Registered envelope
                                                                estimate at
                                                                (f, κ) = (0, 1)
     Share of true fouls called inside                           0.791 [0.749, 0.825]                  [0.695, 0.886]
     the review scope
     Uncalled true fouls per game                                0.733 [0.598, 0.920]                  [0.090, 1.219]
     inside the review scope
     Prevalence: share of review-scope                           0.032 [0.030, 0.034]                  [0.007, 0.036]
     segments that should be called
     False-call rate per non-foul                                0 (assumed)                           0–0.05
     segment



                                    1      0.79      0.84       0.86        0.87     0.88       0.89
                                                                                                            0.85


                                   0.9     0.77      0.82       0.85        0.86     0.87       0.87
                  completeness κ




                                                                                                            0.80


                                   0.8     0.75      0.80       0.83        0.84     0.85       0.86
                                                                                                            0.75

                                   0.7     0.73      0.78       0.81        0.83     0.84       0.84
                                                                                                            0.70

                                   0.6     0.69      0.75       0.79        0.80     0.81       0.82
                                                                                                            0.65
                                            0        0.01       0.02        0.03     0.04       0.05
                                         false-call rate f (hatched: above what the listed calls allow)



           Figure S9: The share of true fouls called in the review scope over the registered
           grid of the false-call rate f and the listing completeness κ, with the registered
           single-index model. Hatched columns are false-call rates above the range the
           listed calls allow (about 0.002–0.004); the feasible values are in Table S46 and
           the registered envelope in Table S47.


S10.2    Retention and linkage
Why listed plays fail to link. Path 2 (Section S2.1) resolves both named players, takes the
running-clock frames whose game clock lies within [−1, +2] s of the reported clock, and links
the pair’s segment overlapping them with the smallest closest distance. Each unlinked listed
non-call is classified by the first step that fails, with the pair’s segments also searched within
±6 s of the reported clock:




                                                                       76
            Table S48: Share of true fouls called under a constant false-call rate per
            non-foul segment (the registered parametrisation) at the mean rates the listed
            calls imply, with 95 % game-cluster bootstrap intervals (exploratory). The
            anchored envelope of Table S49, which spreads the false calls in proportion to
            P (call)(1 − PPV), has its maximum at 0.790 (0.818 with sampling).

                        κ     f        Share of true fouls called [95 % CI]
                        1.0   0        0.791 [0.747, 0.827]
                        1.0   0.0021   0.801 [0.761, 0.835]
                        1.0   0.0031   0.806 [0.769, 0.839]
                        1.0   0.0041   0.811 [0.775, 0.844]
                        0.6   0        0.695 [0.641, 0.743]
                        0.6   0.0021   0.707 [0.657, 0.752]
                        0.6   0.0031   0.714 [0.667, 0.758]
                        0.6   0.0041   0.720 [0.674, 0.764]

            Table S49: Review-scope levels with the false-call rate anchored on the listed
            calls and the correct calls down-weighted by the expected share of rule false
            calls, over m ∈ {1, 1.5, 2} and κ ∈ [0.6, 1] (exploratory). The columns with
            m = 1 take the league’s assessment as it stands and are the anchored registered
            computation archived in Appendix A of the main text; the whole grid adds
            grading error (m > 1, Section S1.5). Missed fouls per game are the expected
            uncalled true fouls among the 24,522 proximity segments of the bounds analysis,
            per game (222 games); listed plays that do not link to a segment are not added
            as segments (Section S10.2 classifies the unlinked rows by reason), so the values
            are not comparable with the play count 170/223 = 0.762.

 Quantity                     m = 1,            m = 1:            Whole (m, κ) grid,      Whole grid:
                              κ ∈ [0.6, 1]:     including         with grading error      including
                              point estimates   sampling          (m > 1): point          sampling (union
                                                                  estimates               of 95 % intervals)
 Share of true fouls called   0.694–0.790       0.640–0.818       0.675–0.790             0.619–0.818
 Uncalled true fouls per      0.682–1.134       0.575–1.407       0.681–1.134             0.575–1.407
 game inside the review
 scope
 Share of review-scope        —                 —                 0.028–0.034             —
 segments that should be
 called
 Implied mean false-call      0.0021            —                 0.0021–0.0041           —
 rate per non-foul
 segment



   Reason                                                        INC    CNC       Frame

   No segment of the pair within ±6 s (no detected contact)      24     132       Outside
   No running-clock frame in the window (tracking hole)          12     117       Outside
   A segment of the pair near the clock, outside the window      6      58        Inside, not matched
   A player name not resolved                                    3      26        Unknown
   Total                                                         45     333

   The overall linkage rates are similar, 125/170 = 0.735 for INC and 1,142/1,475 = 0.774
for CNC, and so are the failure profiles: 53 %, 27 %, 13 % and 7 % of the unlinked INC in
the four classes, 40 %, 35 %, 17 % and 8 % of the unlinked CNC. The higher share without a


                                                    77
segment among missed calls fits contacts that the distance threshold of the segment rule does
not register. Of the in-frame cases, 5 INC and 46 CNC (on 5 and 45 distinct segments) have a
nearest candidate that is uncalled, carries no record and lies in the matched scope; with them
added to the label of Table 4 of the main text (124 INC, 1,142 CNC listed) the quantities of
that table change little (Section S8.4). The unlinked calls lie outside the frame: of the 113 CC
and 8 IC, 111 and 8 match a play-by-play foul that no segment carries, and 2 CC match no
play-by-play foul.
   The label of Table 4 of the main text is therefore listing and linkage jointly, Ṽ = V L, and
it describes the league’s listing only if the ratio of the linkage probabilities of missed calls and
correct non-calls does not vary with the score. Unlinked plays outside the frame have no score,
so the condition can be studied only where linkage is possible: among the listed non-calls
whose pair has a segment within ±6 s, the linkage rate is 0.954 for INC (n = 131) and 0.952
for CNC (n = 1,197: 1,139 linked rows whose segment has a calling score plus 58 unlinked
candidates; three more linked rows lie on take-foul segments, which have no score), and the
logistic slope of linkage on the calling score of the linked segment or the nearest candidate is
0.45 [−0.69, 1.41] and 0.51 [0.30, 0.76] (300 game-cluster resamples). The two curves have the
same level and similar slopes, so the condition is not contradicted where it can be studied, but
the slope for missed calls is imprecise, and outside that range linkage cannot be studied along
the score.
   Labels and weights of the listing model. The listing model of uncalled segments
needs a label for “listed”, and the reports contain events that the segment frame does not.
Table S50 gives, by segment class, the counts and the role of each class under the two labels
and in the retention-weighted rows: the analysed-records label V · R (Tables S33 and S34)
estimates the listing after the project’s retention, and the label Ṽ = V L (Table 4 of the main
text, Table S31) the listing jointly with successful linkage.
   From report rows to segment labels. A segment can carry more than one linked
record, so the segment analyses need a rule for its label. The single rule of Section S8.4 reads:
a called segment is CC if it carries a CC record and IC otherwise, and its non-call records are
call-status conflicts, kept apart and not used; an uncalled segment is INC if it carries an INC
record and CNC otherwise; same-class duplicates collapse. Table S51 gives the segments of
the matched scope that carry linked records, by the records they carry: no called segment
carries only non-call records, and no uncalled segment carries a call record. Table S52 follows
every report row of the intersection games to where it ends; the 5 CNC rows on the 5 uncalled
segments that also carry an INC record are other-class conflicts. Under the rule the labelled
segments are 467 CC, 38 IC, 123 INC and 1,093 CNC, against 454, 37, 119 and 1,097 under
the first-record rule of Table S50 and Table 4 of the main text, and a missing label is a pure
matching failure.
   The project’s retention. The analysed records are the listed plays the project retained:
usable pre-play tracking, a linked segment, and not a pilot play. Retention differs by assessment
(Table S53): missed calls are retained less often, through the pilot draw and their lower linkage
rate, so the analysed records under-list misses relative to the reports — a property of the
project, not of the league’s listing. Weighting the analysed records by report rows over analysed


                                                78
           Table S50: Segment classes of the matched review scope and of the report
           rows, with their listed counts by assessment and their role in the listing and
           propensity models under the label V · R (analysed records, Tables S33–S34),
           under the label Ṽ = V L (every linked record, Table 4 of the main text) and in
           the retention-weighted rows (exploratory). Non-analysed records are pilot or
           unusable; none is retained only for a sensitivity analysis. Rows 1 and 3 count
           records and row 2 counts segments by the first linked record; they differ by 3
           CC, 2 INC and 4 CNC through six segments that carry a non-analysed record
           beside an analysed one. The retention-weighted rows are a sensitivity only: the
           non-analysed linked segments are unlisted with weight 1 while their report rows
           enter the reweighting totals, so they count on both sides, and the rows assume
           that report rows linked to no segment resemble the linked ones. The remaining
           report rows are second records on labelled segments, non-call records on called
           segments, or rows linked outside the matched scope (Table S52).

Class                               CC / IC / INC /        Label V · R      Label Ṽ       Retention-
                                    CNC                                                    weighted rows
                                                                                           (sensitivity)
Segment linked to an analysed       435 / 36 / 105 /       Listed           Listed         Weighted up to all
record                              1,064                                                  report rows
Segment linked to a record of any   454 / 37 / 119 /       Listed only if   Listed         Non-analysed:
retention status (the row above     1,097                  analysed                        unlisted, weight 1
included)
Non-analysed linked records in      Pilot 7 / 0 / 15 /     Unlisted         Listed         Unlisted, weight 1;
the review scope                    18; unusable 15 / 1                                    report rows in the
                                    / 1 / 19                                               totals
Called segment whose non-call       11 records             Record           Record         Record ignored
record contradicts the                                     ignored          ignored
play-by-play call                                          (unlinked)       (unlinked)
Uncalled segment with no linked     22,669 segments        Unlisted         Unlisted       Weight 1
record
Report row linked to no segment     113 / 8 / 45 / 333     Not modelled     Not modelled   Enters the
(no segment of the pair, tracking                                                          report-row totals
hole, a segment outside the
window, or unresolved name;
Section S10.2)




           Table S51: Segments of the matched scope that carry linked records, by call
           status and the linked records they carry (exploratory).

                    Call status     Linked records on the segment           Segments
                    Called          CC only                                 452
                    Called          CC and CNC                              13
                    Called          CC and INC                              2
                    Called          IC only                                 36
                    Called          IC and CNC                              2
                    Uncalled        CNC only, one record                    1,077
                    Uncalled        CNC only, two records                   16
                    Uncalled        CNC and INC                             5
                    Uncalled        INC only                                118




                                                      79
           Table S52: Every report row of the intersection games by where it ends under
           the single label rule of Section S8.4, by assessment (exploratory).

            Where the report row ends                           CC      IC    INC    CNC
            Label of its segment                                467     38    123    1,093
            Same-class duplicate                                0       0     0      16
            Other-class conflict on an uncalled segment         0       0     0      5
            Non-call record on a called segment                 —       —     2      15
            Linked outside the matched scope                    11      1     0      13
            Unlinked                                            113     8     45     333
            Report rows                                         591     47    170    1,475


records by assessment gives a share of true fouls called at (0, 1) of 0.763 [0.724, 0.804] and a
propensity slope of 0.389 [0.222, 0.556] (Table S54). The weights correct the overall difference
in retention; the conditional slope needs, in addition, that the ratio of retention between correct
and missed calls does not vary with the score (Section 4.2 of the main text). Only usability
can be checked against the score: among linked records outside the pilot, the logistic slope of
“usable” on z is −0.22 for correct calls (15 of 460 unusable), 0.58 for missed calls (1 of 110)
and 0.16 for correct non-calls (19 of 1,120), uninformative for the missed calls; the slope of
being analysed on the score among the 467 linked correct calls, 445 analysed, is −0.33 [−0.70,
0.04], the direction that understates the propensity slope; a linkage failure has no score, and
the pilot draw was random.

           Table S53: Report rows of the intersection games and the analysed records of
           Table 1 of the main text, by assessment (contact fouls, take fouls removed).

                    Assessment    Report rows    Analysed records       Retention
                    CC            591            445                    0.753
                    IC            47             37                     0.787
                    INC           170            109                    0.641
                    CNC           1,475          1,101                  0.746


           Table S54: The registered model-based slope and share of true fouls called
           at (f, κ) = (0, 1), against the same quantities with and without the retention
           weights in one run of 300 game-cluster resamples (exploratory). The registered
           interval of the share is from 500 resamples and is the one quoted in the main
           text.

   Fit                             Propensity slope [95 % CI]         Share of true fouls called [95 %
                                                                      CI]
   Registered computation, 500     0.390 [0.220, 0.577]               0.791 [0.749, 0.825]
   resamples
   Unweighted, 300 resamples       0.390 [0.221, 0.569]               0.791 [0.755, 0.824]
   Retention-weighted, 300         0.389 [0.222, 0.556]               0.763 [0.724, 0.804]
   resamples


   Linkage weights. Weighting each listed true foul by the inverse linkage rate of its
assessment-by-play-type cell — the cells of CC and INC by the five play types, with linkage


                                                80
rates between 0.60 (INC, screen) and 1.00 (INC, block/charge) — the slope of logit e on the
calling score is 0.441 [0.275, 0.614] from 1,000 game-cluster resamples, against the registered
0.390 [0.220, 0.577] (500 resamples; [0.234, 0.561] with 2,000); the share of true fouls called at
(f, κ) = (0, 1) is 0.776, 0.773 with weights for the pilot draw alone and 0.756 with both sets of
weights. The weights steepen the slope rather than flatten it.
   Retention and group differences. The tipping ratio for a difference between groups
needs, besides the ratio of completeness, equal relative retention of correct and missed calls
(CC:INC) in the groups compared. Linkage of usable missed calls varies by play type: 0.60
for screens against 0.89 for screen calls, and 0.82–1.00 for the missed calls of the other types
against 0.88–0.92 for their calls. For the screen contrast defined by the play type of the reports’
text, the analysed true fouls are 24 CC and 16 INC among screens and 421 CC and 93 INC
among the rest, a raw tipping ratio of 3.02; weighted by inverse linkage by assessment and
play type they are 27.0 / 26.7 and 474.8 / 106.3, and the ratio is 4.41. Missed screen fouls are
retained less often than screen calls, so the unweighted contrast understates the difference. The
check uses the text-defined play type; the registered R2 contrast uses the geometric candidate
frame.
   The calls are linked to the tracking through the play-by-play (Path 1) and the non-calls
through a pair search around the reported clock (Path 2), so SA2 and the propensity compare
records linked by different paths. Re-linking the CC records by Path 2 links 433 of 445, of
which 416 (96.1 %) land on the same segment as by Path 1; SA2 and the slope are unchanged
(Table S55).

                 Table S55: CC records linked by the non-call path (exploratory).

     Statistic                                 CC by Path 1            CC by Path 2
                                               (registered)
     SA2 AUC (CC vs INC)                       0.640 [0.580, 0.699]    0.639 [0.577, 0.698]
     Record-level slope of logit e on the      0.391                   0.382
     calling score


   Records with mismatched offence and defence roles, far records, and duplicate
segments. In some records the recorded offence and defence are reversed. The possession
ledger of the data-preparation layer, which can lag at changes of possession, explains part of
this: in the audit set of the role-corrected rerun below, the correction fixes 34 of 88 mismatched
records, and most of the rest lie well inside a possession. In 86 of the 1,519 eligible analysed
records — 13 CC, 8 INC and 65 CNC; loose-ball plays and records without a committing side
excluded — the reversal is visible (a lower bound for the 1,692 analysed records) against the
committing and disadvantaged players of the report; among shooting fouls it affects 61 of 677
(9.0 %). Without them the main test is 0.476 [0.422, 0.531] and SA2 is 0.629 [0.567, 0.687];
the record-level slope of logit e on the calling score is 0.357 against the record-level 0.391.
   A further sign of role reversal is a set of far records: 152 analysed records (38 CC, 15 INC,
96 CNC, 3 IC) in which the defender is more than 50 ft from the attacked basket. In every
one of them both players are within 47 ft of the other basket, and in 49 of the 53 true fouls
within 25 ft of it; the play is at the end the recorded offence defends. Shooting fouls cannot

                                                81
occur there, and among the far records 58 of the 59 shooting fouls have the recorded roles
opposite to the report’s committing side — 58 of the 61 role-mismatched shooting records are
far records, and 13 of the 53 far true fouls are among the 86 role-mismatched records. For
personal and loose-ball fouls the report does not fix which team was on offence, so the check
cannot be made, and some are plausibly genuine backcourt plays: 34 % of the far records fall
in the last 24 s, against 18 % of the other records, which fits inbound and press situations.
The far records are spread over 103 of the 221 games and no period, so the cause is not a
period-level direction error. Part of the reversal is a timing error at the ledger’s possession
boundaries, concentrated in the first two seconds or so after a ledger possession starts, mostly
after a made free throw, a made basket or a defensive rebound, and among the season’s called
shooting and personal fouls the play-by-play fouler is the recorded offensive player for 30 % of
those within 0.5 s of a possession start, against 1.5 % beyond 5 s; 104 of the 152 far records
lie within 3 s of a possession start. Without all 152 far records the main test is 0.489 [0.431,
0.545] (94 INC against 1,005 CNC), and without the far and the role-mismatched records
0.491 [0.434, 0.548]; SA2 is 0.632 [0.565, 0.694] and 0.635 [0.567, 0.697]; the propensity slope
without the 53 far true fouls is 0.383 [0.195, 0.585]. Every zone and reading is unchanged. We
corrected the roles in this project, without a new data-preparation release (below).
   Five segments enter the main test as both a listed missed call and a listed correct non-call;
without them the main test is 0.466 [0.410, 0.524].
   One record per segment. The unit of the segment-level analyses is the segment, each
counted once. Thirty-two analysed segments carry two records, and on 11 listed non-call
segments the same pair is called shortly afterwards in the play-by-play. Removing either set,
or both, leaves the segment-level test, the slope and the share where they were (Table S56;
exploratory).
           Table S56: One record per segment (exploratory): segment-level INC-vs-CNC
           AUC (INC / CNC segments), propensity slope and share of true fouls called at
           (0, 1).

    Sample                                        Segment-level            Slope   Share called
                                                  INC-vs-CNC AUC
    All                                           0.468 (105 / 1,084)      0.390   0.791
    Without the segments carrying two records     0.471 (104 / 1,055)      0.388   0.792
    Without the non-call segments on which the    0.470 (105 / 1,073)      0.390   0.791
    pair is called
    Without both                                  0.471 (104 / 1,055)      0.388   0.792


   Slope under the shared-segment rule. With the rule that prefers a true-foul record
on the segments linked to two records, the propensity slope is 0.391 [0.232, 0.575]; it is also
robust to the linking path (0.382, Table S55) and to the role-mismatched records (0.357).

A role-corrected rerun (post-hoc)

The rule. This rerun is post-hoc and not registered; the registered results remain the paper’s
results. For a segment whose closest approach lies within 3 s of the start of its ledger possession,
the offence becomes the team of the last ball handler before the closest approach, taken from

                                                 82
the per-frame handler table of the data-preparation layer. Two safeguards were added after a
trial run, which changed 89,345 segments (8.5 %) and reversed dead balls after made baskets,
where the last handler is the scorer, whose team is by then defending: the handler frame must
be at most 1 s before the closest approach, and the ledger is overridden only if no player of the
ledger offence has held the ball between the possession start and the closest approach. The
rule uses only the ledger and the handler table, no report information, and applies alike to
called and uncalled segments. It changes the roles of 53,309 of the 1,052,162 segments (5.1 %),
212 of them called. Every feature was rebuilt on the corrected roles, the five-fold calling model
refitted and the main analyses recomputed; detection and the segments are unchanged.
   Two checks. Among the season’s 18,060 called shooting and personal fouls, which were
used to set the safeguards, the play-by-play fouler is the recorded offensive player in 10.9 %
against 30.0 % before correction within 0.5 s of the possession start, 6.2 % against 8.9 % at
0.5–1 s, and near the floor of about 1.5 % beyond; 1.69 % against 1.95 % over all of them. The
audit set is the 1,530 confirmatory records whose report fixes the committing side (loose balls
excluded), taken before the final exclusion of the records linked to end-game take fouls; they
were not used to set the rule. In it the records whose roles contradict the report fall from 88
(14 CC, 8 INC, 66 CNC) to 70 (10, 4, 56), and among shooting fouls from 61 to 44 of 677: 34
records are fixed and 16 introduced. The audit set includes 11 records linked to end-game take
fouls, which the analysed records exclude (2 of them mismatched). Among the 1,519 analysed
records of the paragraph on mismatched roles above, the total number of mismatched records
falls from 86 to 67; the counts of fixed and introduced records above refer to the audit set.
The 16 introduced all lie within 3 s of a possession start, mostly a shot contact right after
a defensive rebound, where the ledger was right and the handler table gives the ball to the
defender at contact (a block or a touch). Most of the 54 left are not boundary cases: their
median is 15 s after the possession start, and 70 % are far records. They point to other sources,
ledger errors elsewhere or non-call records linked to a segment of another possession.
   Results. Table S57 sets the registered results against the role-corrected ones. Every zone
of the three-zone rule is unchanged; the slope stays positive, with every interval excluding
0; under complete listing the prevalence gradient is still about an order of magnitude; under
proportional selection no difference is detected up to the cap onset; R1–R3 keep their sign;
and the close-late reading is unchanged. The largest change is R2, whose tipping ratio falls
from 3.87 to 3.34 as three missed screen fouls leave the configuration. The count bound uses
counts only and is unaffected.
   Boundary segments removed throughout. A simpler check needs no correction rule.
The segments whose closest approach lies within 3 s after the start of their ledger possession
are removed from the training folds of the calling model, which is refitted with the registered
specification and folds, and from every evaluation: 156,569 segments (14.9 %; 7.8 % of the
called and 15.0 % of the uncalled ones) and 186 analysed records. Of the 540 listed true fouls,
477 are kept; the 63 removed are 48 CC and 15 INC. The rule uses no report information and
treats called and uncalled segments alike. The refitted score (out-of-fold calling AUC 0.839 on
the remaining segments) gives a main test of 0.496 [0.439, 0.553] (94 INC against 982 CNC;
insufficient), SA2 of 0.620 [0.556, 0.684] (inconclusive) and a slope of 0.344 [0.161, 0.529] (2,000


                                                83
           Table S57: The registered results against a post-hoc rerun with the offence
           and defence roles corrected near possession starts (exploratory, not registered);
           95 % game-cluster intervals. The factors use each tag’s 10th–90th percentile
           span of the score among the listed true fouls (3.474 registered, 3.349 corrected).

Quantity                                        Registered                    Role-corrected
Calling model, out-of-fold AUC (all             0.841                         0.834
segments)
Main test, INC vs CNC                           0.469 [0.415, 0.526],         0.471 [0.414, 0.530],
                                                insufficient                  insufficient
SA1, shooting and screen                        0.455 [0.364, 0.545]          0.468 [0.375, 0.559]
SA2, CC vs INC                                  0.640 [0.580, 0.699]          0.629 [0.568, 0.689]
SA5, gradient boosting                          0.471 [0.411, 0.534]          0.473 [0.412, 0.534]
N1 body / N1 arm                                0.648 / 0.632                 0.631 / 0.631
N2 / N3 / N4                                    0.503 / 0.518 / 0.522         0.503 / 0.516 / 0.527
Propensity slope (registered computation,       0.390 [0.220, 0.577]          0.383 [0.184, 0.585]
500 resamples)
Propensity slope (2,000 resamples)              [0.234, 0.561]                [0.203, 0.575]
Cancelling factor, 10th–90th percentile         3.88                          3.61
Combined factor at which the 95 %               2.25                          1.98
interval reaches 0
Share of true fouls called (registered model,   0.791                         0.794
κ = 1, f = 0)
Count bound                                     0.777 [0.744, 0.806]          The same (counts only)
Prevalence ratio, complete listing (matched     12.06 [9.79, 14.85]           11.11 [9.03, 13.57]
population, 2,000 resamples)
Table 4 of the main text, complete joint        11.27 [9.39, 13.34]           10.73 [8.63, 12.67]
listing
Table 4, proportional selection, c̃ = 1         0.86 [0.59, 1.24]             0.92 [0.60, 1.34]
Table 4, c̃ = 2                                 1.08 [0.74, 1.54]             1.15 [0.75, 1.70]
Table 4, c̃ = 1/ max q                          1.11 [0.78, 1.61]             1.18 [0.77, 1.77]
Table 4, implied INC-vs-CNC AUC                 0.440                         0.449
Table S32, league, complete (2,000              11.24 [9.23, 13.67]           10.70 [8.83, 12.91]
resamples, linkage re-estimated)
Table S32, league, c = 1 / c0 / c = 2           0.88 / 1.14 / 1.10            0.94 / 1.21 / 1.17, every
                                                                              interval containing 1
Cap onset c0 , joint / league                   2.27 / 2.18                   2.24 / 2.14
R1, tipping ratio                               0.29 [0.08, 0.62]             0.28 [0.07, 0.61]
R2, tipping ratio                               3.87 [2.25, 6.54]             3.34 [1.89, 6.11]
R3, tipping ratio                               0.54 [0.25, 0.86]             0.58 [0.28, 0.92]
R1, score-adjusted tipping ratio                0.41 [0.09, 0.94]             0.39 [0.09, 0.92]
R2, score-adjusted tipping ratio                2.73 [1.52, 5.08]             2.41 [1.29, 4.52]
R3, score-adjusted tipping ratio                0.89 [0.40, 1.72]             0.95 [0.43, 1.79]
R2, true fouls in / out (CC share)              0.574 / 0.839                 0.600 / 0.834
Home-court coefficient on logit e               −0.061 [−0.51, 0.43]          −0.058 [−0.51, 0.43]
Close-late odds ratio (second registration)     1.331 [1.218, 1.454], more    1.340 [1.227, 1.464], more
                                                calls                         calls




                                                  84
resamples); the registered score on the same records gives 0.498 [0.441, 0.555], 0.619 [0.556,
0.682] and 0.343 [0.162, 0.526]. Training on segments near the possession boundaries therefore
does not move the results. The shift from 0.469 and 0.390 comes from the evaluation sample,
which loses most far records, those with reversed roles. Every zone and sign is unchanged.
   Limits. The correction is partial: it removes about 40 % of the reversals of the audit set
and introduces about half as many new ones. Its safeguards were set with the called fouls,
so the reports are the only independent check. Most of the mismatches it leaves lie inside
possessions, where the rule does not act.

S10.3     Functional form of the fitted models
The bounds and the levels rest on two linear-logit fits on the calling score (Section 4.3 of the
main text): the propensity e(z) on the listed true fouls and the calling probability PW (D | z) on
the review-scope segments. Tables S58 and S59 compare, in groups of the score, the observed
share with the mean of the fitted probabilities of the units in the group, under the linear logit
and under a natural cubic spline of 3 degrees of freedom, on the segment population matched
to the play set (exploratory, not registered). Both linear-logit fits agree well with the observed
shares overall, in the fitting sample, with one local departure. For the propensity the fitted
mean lies within the Wilson interval of the observed called share in every eighth of the score,
the totals are 435 against 435, and the cancelling ratio is 3.88 [2.27, 7.16] under the linear logit
and 3.56 [1.97, 7.26] under the spline (200 game-cluster resamples; 3.88 [2.22, 7.45] with 1,000
resamples in Section 5.4 of the main text). For the calling probability the top decile is 0.104
fitted against 0.107 observed and the totals are 507.3 calls under the linear logit and 510.4
under the spline against 508 observed; the only local departure is the fourth and fifth deciles,
where the observed call rate lies below both forms. The prevalence ratio between the 90th
and 10th percentiles of the score nonetheless depends on the form — 12.06 [9.79, 14.85] under
the linear logit and 19.68 [12.61, 35.43] under the spline — and so does the γ at which the
exponential-linear completeness gradient cancels it (Section S8.5), 0.68 [0.59, 0.79] and 0.77
[0.66, 0.95]. The difference comes from the two curves’ local shape near the 10th percentile,
where the calling probability is very small, and is not evidence of a misfit; the size of the ratio
                                                                                  P
is read as about an order of magnitude. The weighted listing model satisfies          w (V − q) = 0
with weight 1 for the unlisted segments, which is the only reason why its implied totals differ
from the weighted observed counts in Table S34; both use the same 24,393 segments.
   Direct counts (Table S60). The ratio of the top to the bottom bin is 18.0 [12.2, 31.3] by
quintiles (linear 15.8, spline 24.3) and 30.4 [17.3, 77.5] by deciles (linear 30.1, spline 53.2), so
on the same bins the direct quintile ratio lies between the two fits. These are ratios of bin
means and are not comparable with the model’s point ratio of 11.27 at the 90th over the 10th
percentile; they show that the direct counts, too, give a clear positive gradient. Under complete
listing the fits imply 136.3 listed missed calls (linear; 134.5 spline) against 119 labelled; the
excess lies in quintiles 1–3 (49.2 implied against 37) and is small in quintiles 4–5 (87.0 against
82). In deciles 4 and 5 the direct prevalence, 0.0062 [0.0031, 0.0097] and 0.0053 [0.0027, 0.0084],
lies below both fits (linear 0.0100 and 0.0120, spline 0.0088 and 0.0114): the local departure of



                                                85
           Table S58: The calling propensity by eighths of the calling score among the
           540 listed true fouls: observed called share CC/(CC + INC) with its Wilson
           95 % interval, against the mean fitted propensity of the group under the linear
           logit and under a natural cubic spline with 3 degrees of freedom (exploratory).

        Median z    n     Observed [95 % CI]       Linear logit, mean     Spline, 3 df, mean
        −5.21       68    0.588 [0.470, 0.697]     0.647                  0.629
        −4.24       67    0.821 [0.713, 0.894]     0.734                  0.741
        −3.71       68    0.735 [0.620, 0.826]     0.774                  0.786
        −3.19       67    0.836 [0.729, 0.906]     0.807                  0.817
        −2.65       67    0.836 [0.729, 0.906]     0.839                  0.845
        −2.21       68    0.868 [0.767, 0.929]     0.860                  0.861
        −1.75       67    0.866 [0.764, 0.928]     0.880                  0.875
        −1.20       68    0.897 [0.802, 0.949]     0.904                  0.891

           Table S59: The calling probability in the review scope by deciles of the calling
           score, on the segment population matched to the play set: observed called share
           against the mean fitted calling probability of the decile under the linear logit
           and under a natural cubic spline with 3 degrees of freedom (exploratory).

          Decile         n        Observed       Linear logit, mean    Spline, 3 df, mean
          1              2,440    0.0016         0.0020                0.0011
          2              2,439    0.0037         0.0037                0.0026
          3              2,439    0.0057         0.0050                0.0040
          4              2,439    0.0033         0.0063                0.0056
          5              2,439    0.0021         0.0079                0.0075
          6              2,440    0.0094         0.0101                0.0102
          7              2,439    0.0135         0.0134                0.0143
          8              2,439    0.0246         0.0202                0.0227
          9              2,439    0.0377         0.0357                0.0403
          10             2,440    0.1066         0.1036                0.1009
          Total calls    24,393   508            507.3                 510.4


the calling rate in Table S59 is present in the counts as well, not only in the fit. It does not
change the gradient across the range, and it contributes to the excess of implied missed calls.

S10.4    The main test: inference and robustness
The intervals of the main test and of every analysis built on the calling score are conditional
on the first-stage score. Refitting the first-stage model in every resample leaves the intervals
of the propensity slope and the cancelling ratio essentially unchanged (Section S7.1); that
bootstrap refitted nothing else, so the main test’s AUC, the configuration contrasts and the
other analyses keep that conditioning. Several exploratory checks leave the main test inside
the registered zone: without the 86 role-mismatched records it is 0.476 [0.422, 0.531]; without
the five segments that enter the test as both a listed missed call and a listed correct non-call,
0.466 [0.410, 0.524]; without the 152 far records, 0.489 [0.431, 0.545], and without the far and
the role-mismatched records together, 0.491 [0.434, 0.548] (Section S10.2); and the aftermath
of the contact separates the two listed sets no better than its approach.

                                                  86
            Table S60: Direct prevalence by quintile of the calling score under complete
            listing and the linkage rule, against the fitted prevalence (exploratory). Popula-
            tion: the 24,393 segments matched to the play set (4,878–4,879 per quintile).
            Label: that of Table 4 (the first linked record of any status; records contradicting
            the play-by-play label treated as unlinked). Direct prevalence: (called true-foul
            segments + INC-labelled segments) / segments; a called segment without a
            label counts as a true foul with the quintile’s CC share among its labelled calls.
            Model: π(z) = PW (D | z)/e(z) with false calls set to zero and complete listing,
            under the linear logit and 3-df natural splines, averaged over the quintile. 95 %
            game-cluster intervals from 2,000 resamples.

 Quintile   z range        Called   CC / IC /        Direct              π         π         Implied
                                    INC / CNC        prevalence          linear    spline    INC, linear
                                    labelled         [95 %]                                  (spline)
 1          −8.73 to       13       11 / 1 / 9 /     0.0043 [0.0025,     0.0052    0.0034     11.3 (7.6)
            −5.44                   62               0.0063]
 2          −5.44 to       22       20 / 0 / 13 /    0.0072 [0.0049,     0.0091    0.0078     16.6 (14.4)
            −4.91                   122              0.0097]
 3          −4.91 to       28       26 / 2 / 15 /    0.0084 [0.0062,     0.0134    0.0131     21.3 (20.8)
            −4.38                   160              0.0112]
 4          −4.38 to       93       85 / 6 / 28 /    0.0235 [0.0195,     0.0228    0.0249     29.2 (31.3)
            −3.48                   201              0.0277]
 5          −3.48 to       352      312 / 28 / 54    0.0773 [0.0697,     0.0814    0.0830     57.8 (60.3)
            0.05                    / 552            0.0845]


     An exploratory check asks whether the aftermath of a contact, which no pre-whistle feature
may use, separates the listed missed fouls from the listed correct non-calls. The features are
read from the 25 Hz tracking relative to t0 , the segment’s window end, which for these non-calls
is almost always the closest approach; a velocity is the displacement between the frames nearest
to the two ends of an interval, divided by the interval’s length. The offensive player’s speed
before contact is the mean over [t0 − 0.3 s, t0 ] and after contact over [t0 + 0.2 s, t0 + 0.6 s],
in ft/s; the deceleration is their difference, positive when the player slowed; the turn is the
angle in degrees between the two mean velocities, missing if either speed is below 0.5 ft/s; the
defender’s speed and turn are defined in the same way; the pair separation is read at t0 + 0.5
s, in ft; the change in the ball’s distance is the ball-to-offensive-player distance at t0 + 0.5 s
minus that at t0 , positive when the ball moved away; and the ball rise is the maximum ball
height over [t0 , t0 + 1 s] minus the height at t0 , in ft. A cross-fitted model on game folds, with
an out-of-fold AUC and a game-cluster bootstrap interval, gives 0.530 [0.476, 0.587] from the
post-contact features alone and 0.529 [0.474, 0.585] with the pre-whistle calling score added; the
registered main test is 0.469 [0.415, 0.526] (Table S61). The model is an L2 -penalised logistic
regression; the penalty is chosen by inner 5-fold cross-validation over C ∈ {0.01, 0.1, 1, 10}
on log loss, and the features are standardised, with median imputation and a missing-value
indicator per feature, the missing shares being 0.2–6.0 % by feature. The class means differ in
the expected directions — the offensive player decelerates more and the defender turns more
on the listed missed fouls — and the separation is nonetheless near one half. The analysis is a
further post-hoc description of the two listed sets and is not a test of anything registered.




                                                    87
           Table S61: INC against CNC with post-contact kinematics (exploratory):
           out-of-fold AUC with a game-cluster bootstrap interval, and the feature means
           by class (109 INC, 1,101 CNC records). Each mean is over the records with
           the feature available (last column); the deceleration is the mean of the paired
           differences over the records with both speeds (103 INC, 1,065 CNC), on which
           the speed before contact averages 6.628 and 6.921 and after contact 5.678 and
           6.263. The models use every record, with imputation.

 Model or feature                              INC                      CNC          Valid n, INC /
                                                                                     CNC
 AUC, post-contact features only               0.530 [0.476, 0.587]
 AUC, pre-whistle calling score and            0.529 [0.474, 0.585]
 post-contact features
 AUC, registered main test (pre-whistle        0.469 [0.415, 0.526]
 score)
 Offensive player’s speed before contact,      6.543                    6.88         109 / 1,097
 [t0 − 0.3, t0 ] (ft/s)
 Offensive player’s speed after contact,       5.678                    6.256        103 / 1,069
 [t0 + 0.2, t0 + 0.6] (ft/s)
 Offensive player’s deceleration, before       0.949                    0.658        103 / 1,065
 minus after (ft/s)
 Offensive player’s turn (degrees)             50.233                   48.848       99 / 1,039
 Defender’s speed after contact (ft/s)         5.799                    6.167        103 / 1,069
 Defender’s turn (degrees)                     54.119                   45.263       99 / 1,043
 Pair separation at t0 + 0.5 s (ft)            2.734                    2.97         104 / 1,074
 Change in the ball’s distance to the          1.114                    1.528        103 / 1,067
 offensive player, t0 + 0.5 s minus t0 (ft)
 Ball rise over [t0 , t0 + 1] (ft)             1.934                    2.479        109 / 1,099


S10.5     The propensity and the contrasts: other robustness
The cancelling ratio. The registered grid stops at κ = 0.6. With the false-call rate anchored
on the listed calls as in Section S10.1 (m ∈ {1, 1.5, 2}) and κ ∈ {0.5, 0.4, 0.3}, Table S62 gives
the levels. On the logit scale logit ẽ(z) = logit e(z) − log κ(z), so cancelling the registered slope
of 0.390 needs completeness to fall with the calling score: across the 10th–90th percentile
range of the score (3.47 units) the ratio of completeness between the two ends would have to
be exp(−0.390 × 3.47) = 0.258, that is, the most call-like missed fouls listed at about 0.26
of the least call-like — at about 0.26 if the 10th percentile is listed completely. The point
estimate of the ratio, 3.878, lies outside the registered grid and outside the grid extended to
0.3, whose maximum ratio is 3.33. With the slope and the score range refitted in each of 1,000
game-cluster resamples, the ratio is 3.88 [2.22, 7.45] (with the range fixed at 3.47, [2.26, 7.20];
the slope in the same resamples 0.390 [0.234, 0.567]); 0.4 % of the resamples fall at or below
1.67, the largest ratio the registered grid can produce, and 30 % at or below 3.33, the largest
the extended grid can produce. With its sampling error, the sign of the slope survives any
completeness gradient the registered grid allows, but not every gradient the extended grid
allows. Over all review-scope segments rather than the listed true fouls the range is 3.15 and
the ratio 3.42 [2.01, 5.68]. In the other direction, a completeness that rises with the score —
the direction a materiality judgement is more likely to produce — makes the observed slope
an underestimate of the true one. The range of κin /κout attainable under a grid [κmin , 1] is


                                                 88
[κmin , 1/κmin ]: 0.60–1.67 for the registered floor of 0.6, 0.50–2.00 for 0.5, 0.40–2.50 for 0.4 and
0.30–3.33 for 0.3; Figure 3 of the main text draws the first and the last as its two bands.
   Completeness and retention together. With log κ(z) and log{rCC (z)/rINC (z)} linear
in z, with slopes γ and τ , the observed slope is bobs = b − γ + τ , so the two enter only through
γ − τ and the slope is cancelled along the line γ − τ = −0.390. Across the 10th–90th percentile
range of the score (3.474 units) the cancelling factor exp(0.390 × 3.474) = 3.88 is the product
of the fall in completeness and the rise in relative retention: completeness halved with relative
retention rising by 1.94, the registered grid’s largest completeness factor (1.67) with relative
retention rising by 2.32, or the extended grid’s largest (3.33) with relative retention rising by
1.16. With the sampling error of the slope (0.390 [0.220, 0.577] in the registered computation
with 500 resamples; [0.234, 0.561] with 2,000, used here), its 95 % interval reaches 0 at a
combined factor of 2.25 and lies entirely below 0 beyond 7.02 (Figure S10). Only one direction
can be checked: the retention of correct calls falls slightly with the score (−0.33 [−0.70, 0.04]),
which pushes τ the way that understates the slope; the retention of missed calls along the
score is not observed.
             Table S62: Review-scope levels with the completeness grid extended below its
             registered floor (exploratory): false calls anchored on the listed calls and correct
             calls down-weighted by the expected share of rule false calls (m ∈ {1, 1.5, 2}),
             κ ∈ {0.5, 0.4, 0.3}; point estimates with 95 % game-cluster bootstrap intervals
             (100 resamples).

       κ      m     Share of true fouls        Uncalled true fouls        Share of        Implied
                    called [95 % CI]           per game [95 % CI]         segments        mean f
                                                                          that should
                                                                          be called
       0.5    1.0   0.654 [0.597, 0.692]       1.360 [1.147, 1.687]       0.036           0.0021
       0.5    1.5   0.644 [0.588, 0.683]       1.359 [1.146, 1.687]       0.035           0.0031
       0.5    2.0   0.634 [0.575, 0.673]       1.359 [1.146, 1.686]       0.034           0.0042
       0.4    1.0   0.602 [0.542, 0.643]       1.698 [1.433, 2.106]       0.039           0.0021
       0.4    1.5   0.592 [0.533, 0.633]       1.697 [1.433, 2.106]       0.038           0.0032
       0.4    2.0   0.582 [0.520, 0.623]       1.697 [1.433, 2.106]       0.037           0.0042
       0.3    1.0   0.532 [0.471, 0.575]       2.260 [1.912, 2.804]       0.044           0.0021
       0.3    1.5   0.522 [0.461, 0.564]       2.260 [1.911, 2.804]       0.043           0.0032
       0.3    2.0   0.511 [0.448, 0.553]       2.260 [1.911, 2.804]       0.042           0.0042


   Context and construction. A score without the team-foul context features, which can
count the call itself in a few called segments, reproduces the registered results: main test 0.465
[0.411, 0.519], propensity slope 0.408 [0.263, 0.572] and share called 0.790, against 0.390 and
0.791 registered. The construction checks of the segments are in Section S4.1.
   Configuration contrasts adjusted for the calling score. The registered tipping ratios
compare the raw called shares inside and outside each configuration; because the inside and
outside groups also differ in their calling score, the adjusted version estimates the configuration
coefficient θ in logit e = a + bz + θ 1{inside} on the listed true fouls and reports ρ∗ = exp(−θ)
(Table S63). The range of κin /κout attainable under the registered completeness grid [0.6, 1] is
0.60–1.67, and under the grid extended to 0.3 it is 0.30–3.33 (above).
   Within the screen candidates, listed true fouls with the screener’s off-path speed at or


                                                     89
                                         0.8                                                                                1.000
                                                      b = 0 (γ − τ = −0.39)
                                                      95 % interval of b reaches 0
                                                      95 % interval of b lies below 0
                                         0.6
τ: slope of log rCC/rINC on the score




                                                                                                                            0.975




                                                                                                                                    bootstrap share with b > 0
                                         0.4



                                         0.2                                                                                0.500



                                         0.0

                                                                                                                            0.025

                                        −0.2



                                        −0.4                                                                                0.000
                                           −0.8 −0.6 −0.4 −0.2           0.0     0.2     0.4
                                               γ: slope of log completeness on the score

                                           Figure S10: Joint sensitivity of the propensity slope to completeness and
                                           relative retention (exploratory). Over the plane of γ, the slope of log complete-
                                           ness on the calling score, and τ , the slope of the log ratio of the retention of
                                           correct to missed calls, the shading gives the share of the 2,000 game-cluster
                                           bootstrap slopes that remain positive after the shift γ − τ ; the solid line is b = 0
                                           (γ − τ = −0.39), the dashed line marks where the 95 % interval of b reaches 0
                                           and the dotted line where it lies below 0. The point marks γ = τ = 0. The
                                           hatched band, γ ∈ [−0.148, 0] at any τ , marks the completeness gradients the
                                           registered grid allows on the side where completeness falls with the score (a
                                           factor of at most 1.67 across the 10th–90th percentile range). The factors 2.25,
                                           3.88 and 7.02 are computed with the observed 10th–90th percentile span of the
                                           score among the listed true fouls (3.474) held fixed.




                                                                                     90
           Table S63: Configuration contrasts adjusted for the calling score (exploratory):
           the coefficient θ and the adjusted tipping ratio, with 95 % intervals; the ratio’s
           interval from 2,000 game-cluster resamples and, for R1–R3, the profile-likelihood
           interval (records treated as independent). The resampled intervals are those of
           Table 5 and Figure 3 of the main text: 2,000 game-cluster resamples; across
           eight seeds the ends vary by up to 0.1 for R2 (another run of 2,000 gave [1.53,
           4.83]).

 Configuration                  CC / INC inside    θ [95 % CI]           ρ∗ adjusted            Profile
                                                                         [2,000                 likelihood
                                                                         resamples]
 R1: drive, no legal            64 / 5            +0.900 [+0.061,        0.41 [0.09, 0.94]      [0.14, 0.97]
 guarding position, outside                       +2.407]
 the restricted area
 R2: screen contact,            39 / 29            −1.005 [−1.624,       2.73 [1.52, 5.08]      [1.52, 4.87]
 screener moving off the                           −0.419]
 defender’s path
 R3: ball close to the          78 / 11           +0.118 [−0.540,        0.89 [0.40, 1.72]      [0.41, 1.77]
 offensive player and rising,                     +0.927]
 no legal guarding position
 Any screen candidate (the      60 / 41            −1.076 [−1.621,       2.93 [1.72, 5.06]      —
 data-preparation layer’s                          −0.540]
 flag on the segment, set or
 moving — the flag on
 which R2 is built; not the
 P4 set of Section S9)


above 1.5 ft/s were called at 0.574 (39 CC, 29 INC) and those below it at 0.636 (21 CC, 12
INC); listed true fouls that were not screens were called at 0.854 (375 CC, 64 INC). The
contrast is between foul types, not between the two sides of the speed threshold. Where
the adjusted intervals fall: the R2 interval [1.52, 5.08] overlaps the range 0.60–1.67 of the
registered grid, the any-screen interval [1.72, 5.06] does not, and neither interval lies inside the
range 0.30–3.33 of the extended grid, within which only the two point estimates (2.73 and
2.93) fall. The artefact reading has an implication for the level: if the screen difference were
entirely a difference in completeness, with the missed screen fouls listed completely and the
missed fouls of the other types listed at 1/2.93 of that rate (the any-screen ratio), the analysed
true fouls (60 CC and 41 INC among the screen candidates, 375 CC and 64 INC among the
rest) give a share of true fouls called of 0.656; with R2’s own counts (39 CC and 29 INC; 396
and 76 among the rest) and its score-adjusted ratio 2.73 the share is 0.648 (0.574 with R2’s
registered ratio 3.87), so about 0.65–0.66, well below the registered 0.79. Values near 0.55–0.60
belong to the rows of Table S62 in which completeness is lowered uniformly, not to this case.
The point and the significance are different questions: removing R2’s point difference needs
a relative completeness of 2.73, outside the registered grid, whereas a relative completeness
inside the registered grid already brings R2’s interval to include no difference, since its lower
end, 1.52, lies below 1.67; for the any-screen candidates even the significance survives the
registered grid. On the coefficient scale, shifting θ by log(1/0.6), the log of the largest relative
completeness the registered grid allows, gives −0.495 [−1.114, 0.092] for R2, an interval that
contains 0, and −0.566 [−1.110, −0.029] for the any-screen candidates, one that excludes it.


                                                  91
The main text (Section 5.6) therefore states that the reports cannot separate the contrast
from a type-dependent completeness — within the registered grid for R2’s significance, of the
size the extended grid allows for either point estimate — and no more.
    Besides a type-dependent completeness, the screen contrast cannot be separated from a
grading standard that differs by type — screens make up 33 of the 170 listed missed calls but
29 of about 590 correct calls, a pattern a type-dependent listing would also produce — or from
who makes the call, since an off-ball screen lies in another official’s primary area, the situation
Sabag et al. (2026) study. R1 rests on a cell of 5 missed fouls.
    End-game fouling situations set aside. The take-foul tag of the play-by-play, on
which A4 rests, is used mainly for off-ball holds and does not identify every end-game fouling
situation: many such fouls are booked as ordinary personal fouls, and among the contact-foul
rows of all 410 report games of the season the reports’ comments contain the words “take”,
“stop the clock” and “attempt to foul” in no row, “intentional” in one correct non-call and
“away from play” in seven. A situation-based filter, which infers no intent, is therefore the only
one available: the review-scope segments in the end-game fouling situations of Section S9.3 —
the follow-up’s filter (trailing defence within 60 s) and the extended filter (trailing defence
within 2:00 for margins of 1–10 points) — were set aside and the propensity slope, the share
of true fouls called at κ = 1 and the score-adjusted tipping ratios re-estimated (Table S64;
exploratory). The slope’s direction holds and the share called rises slightly; the R2 ratio falls
to 2.10 under the follow-up’s filter, with the lower end of its 95 % interval at about 1: [1.01,
4.28] in one run of 2,000 resamples, a lower end of 0.94–1.02 (upper end 4.23–4.50) across eight
seeds, and [1.05, 4.10] by profile likelihood; an earlier run with 300 resamples gave [0.95, 4.15],
which contained 1. Without the filter, R2’s lower end is stably above 1 (1.47–1.57 across the
same seeds). R1’s resampled intervals degenerate at 0 under the filters; its profile-likelihood
intervals are [0.08, 0.99] (follow-up filter) and [0.11, 1.40] (extended filter). Setting these
segments aside changes the population studied, so the resulting shares are not further values
of the bound of Section 3 of the main text: in the subpopulation, the unweighted model gives
0.811 [0.770, 0.849] under the follow-up’s filter and 0.823 [0.775, 0.860] under the extended
filter, and 0.850 [0.809, 0.889] with the constant false-call rate of Table S48 added.
    The slope by foul type. Part of the registered slope lies between foul types. Screens,
and screen candidates above all, are concentrated in the lowest eighth of the score and called
less often (Table S66). Two kinds of estimate in Table S65 must be kept apart. A common
slope with the type held fixed (indicators, play-type effects, or the non-screen subsets) is
smaller, 0.22–0.34 against 0.39, and its interval excludes 0 in each of these specifications except
non-screen by both definitions, which reaches −0.01. Slopes estimated separately within each
type are uneven: 0.452 [0.104, 0.772] within shooting fouls and 0.891 [0.193, 2.086] within
screens, but 0.060 [−0.301, 0.387] within other personal fouls and 0.213 [−0.302, 0.756] within
loose balls, intervals that contain 0. The direction survives in the common slope with type
controls, not demonstrably within every type; the cancelling factors 3.88 and 2.25 of the main
text belong to the pooled registered model, not to these (with play-type effects they are 2.47
and 1.17). Two further checks (Table S65, Panels B and C) separate the two kinds of estimate.
If screens by the candidate flag are listed r times as completely as other fouls, the interval


                                                92
                                          Table S64: The propensity slope, the share of true fouls called at κ = 1 and the
                                          score-adjusted tipping ratios with the review-scope segments in end-game fouling
                                          situations set aside (exploratory, not registered); 95 % game-cluster intervals,
                                          those of the tipping ratios from 2,000 resamples. R2 under the follow-up’s filter:
                                          2.10 [1.01, 4.28] (2,000 resamples; the lower end is 0.94–1.02 across eight seeds;
                                          profile likelihood [1.05, 4.10]).

     Filter                    Segments     True fouls        Slope [95 % CI]        Share called    R1 adjusted ρ∗      R2 adjusted ρ∗      R3 adjusted ρ∗




93
                               removed      removed (CC /                            at κ = 1
                                            INC)
     None (registered slope;   0            0/0               0.390 [0.220, 0.577]   0.790           0.41 [0.09, 0.94]   2.73 [1.52, 5.08]   0.89 [0.40, 1.72]
     share from the
     anchored fit)
     Follow-up’s filter        7,212        103 / 30          0.460 [0.285, 0.678]   0.811           0.34 [0.00, 0.88]   2.10 [1.01, 4.28]   0.86 [0.32, 1.95]
     Extended filter           10,635       157 / 47          0.463 [0.260, 0.671]   0.823           0.47 [0.00, 1.29]   2.49 [1.10, 5.61]   1.06 [0.34, 2.44]
of the pooled slope reaches 0 only at r ≈ 5.7, but that of the slope with play-type effects
at r ≈ 1.4, below R2’s adjusted ratio 2.73 and inside the registered range 0.60–1.67; by the
report’s play type neither reaches 0 up to r = 6. Without the lowest eighth of the score the
pooled slope is 0.27 [0.06, 0.50] and the slope with play-type effects 0.08 [−0.19, 0.37]; the
latter also reaches 0 without the third eighth ([−0.01, 0.45]). Against each departure taken
alone the pooled slope holds up to a screen ratio of about 5.7 or a completeness factor of 2.25;
acting together they bring its interval to 0 sooner: if screen candidates are listed more than
about 1.65 times as completely as other fouls, a gradient inside the registered range (a factor
of at most 1.67) suffices, and at the screen contrast’s ratio of 2.73 a factor of 1.32; the point
estimate stays positive throughout the registered range (Table S65, Panel D). Within types
the direction is suggested, not established. The direction holds for the pooled slope, with a
screen indicator, with play-type effects and without the report’s screen plays; without the
plays that either definition counts as screens the slope stays positive (0.22) but its interval
reaches 0; its size and the geometric reading of Figure S11 are partly a composition effect, and
a type-specific completeness correlated with the score is a mechanism that exp(γz) does not
cover.
            Table S65: The propensity slope by foul type on the 540 listed true-foul
            segments (exploratory), with 2,000 game-cluster resamples (a separate run; the
            main text’s 2,000-resample interval for the registered slope is [0.234, 0.561]).
            “Report screen”: the report’s play type (from the comment text); “candidate”:
            the data-preparation layer’s screen-candidate flag on the segment, also a feature
            of the calling model. Panel A, the slope by specification. Panel B, screens listed
            r times as completely as other fouls (κscreen = r κother ): in the propensity fit on
            the 540 listed true fouls each missed call that is a screen gets weight 1/r; the
            slope with play-type effects barely moves for report screens, since screens are
            one of the play types and a constant completeness within a type is absorbed
            by its intercept, whereas the candidate flag cuts across the play types. Panel
            C, the slope with one eighth of the score left out (eighths of the 540). Panel
            D, candidate screens listed r times as completely as other fouls together with
            a completeness that falls log-linearly along the score, F = κ(z10 )/κ(z90 ) over
            the 10th–90th percentile span of the score among the 540 (3.474): both enter
            the propensity fit as weights on the listed missed calls, 1/r for screens times
            exp(log F/3.474 · (z − median z)), and the slope is refitted in each cell; the
            factors at which the interval reaches 0 are interpolated on F = 1, 1.1, . . . ,
            1.67, 1.8, 2, 2.25, 2.5, 3. At r = 1 the refitted factor is 2.12; the 2.25 of the
            main text is the shift approximation, which leaves out the extra spread from
            weighting, and is kept as reported. Panels B–D: 2,000 game-cluster resamples,
            seed 20261105 (the draws of Table S45, Panel B).

 Panel A: specification            Slope [95 %]                           n (CC / INC)

 Registered, logit e = a + b z     0.390 [0.230, 0.565]                   540 (435 / 105)
 Registered, with report-screen    0.343 [0.168, 0.520]                   540
 indicator
 Registered, with                  0.236 [0.060, 0.424]                   540
 candidate-screen indicator
 Registered, with play-type        0.260 [0.046, 0.465]                   540
 effects (5 types)
 Non-screen by the report          0.321 [0.149, 0.499]                   500 (411 / 89)



                                                   94
Panel A: specification         Slope [95 %]                          n (CC / INC)

Non-screen by the candidate    0.222 [0.002, 0.449]                  439 (375 / 64)
flag
Non-screen by both             0.219 [−0.010, 0.453]                 430 (367 / 63)
Within shooting fouls          0.452 [0.104, 0.772]                  238 (209 / 29)
Within personal (other)        0.060 [−0.301, 0.387]                 177 (142 / 35)
Within screens (report)        0.891 [0.193, 2.086]                  40 (24 / 16)
Within loose balls             0.213 [−0.302, 0.756]                 64 (40 / 24)
Block / charge (text)          not fitted                            21 (20 / 1)
Panel B: screens listed r      Candidate screens: pooled;            Report screens: pooled;
times as completely as         play-type effects                     play-type effects
other fouls
r = 0.5                        0.516 [0.351, 0.689]; 0.378 [0.156,   0.492 [0.327, 0.670]; 0.274
                               0.591]                                [0.059, 0.489]
r=1                            0.390 [0.235, 0.559]; 0.260 [0.045,   0.390 [0.235, 0.559]; 0.260
                               0.469]                                [0.045, 0.469]
r = 1.17                       0.363 [0.209, 0.533]; 0.233 [0.021,   0.373 [0.218, 0.540]; 0.257
                               0.441]                                [0.042, 0.465]
r = 1.5                        0.322 [0.169, 0.491]; 0.194           0.350 [0.196, 0.516]; 0.252
                               [−0.015, 0.401]                       [0.037, 0.461]
r=2                            0.279 [0.126, 0.446]; 0.153           0.328 [0.172, 0.495]; 0.247
                               [−0.055, 0.356]                       [0.033, 0.454]
r = 2.47                       0.251 [0.094, 0.420]; 0.126           0.315 [0.160, 0.481]; 0.245
                               [−0.087, 0.327]                       [0.029, 0.450]
r = 2.73                       0.239 [0.081, 0.408]; 0.113           0.309 [0.154, 0.475]; 0.243
                               [−0.102, 0.318]                       [0.027, 0.450]
r=3                            0.228 [0.069, 0.397]; 0.102           0.305 [0.150, 0.469]; 0.242
                               [−0.114, 0.307]                       [0.027, 0.449]
r=4                            0.198 [0.036, 0.370]; 0.072           0.292 [0.136, 0.457]; 0.241
                               [−0.146, 0.282]                       [0.026, 0.445]
r=6                            0.165 [−0.005, 0.340]; 0.039          0.280 [0.121, 0.444]; 0.236
                               [−0.185, 0.251]                       [0.022, 0.442]
Interval reaches 0 at          r ≈ 5.7; r ≈ 1.4                      not up to r = 6; not up to r = 6
Panel C: one eighth of the     Pooled slope                          With play-type effects
score left out
None (540)                     0.390 [0.235, 0.559]                  0.260 [0.045, 0.469]
The lowest eighth (472 left)   0.266 [0.056, 0.497]                  0.082 [−0.189, 0.366]
Any one of eighths 2–8         0.38–0.43, every interval             0.23–0.30; the interval reaches 0
                               excluding 0                           only without eighth 3 ([−0.014,
                                                                     0.448])
Panel D: candidate screens     F at which the pooled                 F at which the pooled
listed r times as              interval reaches 0 (refitted;         point estimate reaches 0
completely, and a              shift approximation)
completeness gradient F
together
r=1                            2.12 (shift approximation 2.26)       above 3
r = 1.25                       1.91 (1.99)                           above 3


                                              95
 Panel A: specification           Slope [95 %]                          n (CC / INC)

 r = 1.5                          1.74 (1.80)                           2.93
 r = 1.75                         1.62 (1.65)                           2.74
 r=2                              1.52 (1.55)                           2.59
 r = 2.47                         1.38 (1.39)                           2.38
 r = 2.73                         1.32 (1.32)                           2.29
 r=3                              1.27 (1.27)                           2.22
 Pooled slope [95 %] at           F = 1.3; F = 1.5                      F = 1.67; F = 2
 selected points
 r=1                              0.310 [0.155, 0.481]; 0.266 [0.110,   0.232 [0.075, 0.407]; 0.177
                                  0.437]                                [0.019, 0.351]
 r = 1.5                          0.244 [0.091, 0.415]; 0.200 [0.046,   0.168 [0.014, 0.340]; 0.114
                                  0.372]                                [−0.043, 0.287]
 r=2                              0.202 [0.049, 0.371]; 0.160 [0.004,   0.128 [−0.030, 0.299]; 0.075
                                  0.329]                                [−0.087, 0.250]
 r = 2.73                         0.163 [0.004, 0.333]; 0.122           0.091 [−0.073, 0.265]; 0.039
                                  [−0.039, 0.295]                       [−0.127, 0.215]
 r=3                              0.153 [−0.008, 0.324]; 0.112          0.081 [−0.085, 0.256]; 0.029
                                  [−0.050, 0.285]                       [−0.136, 0.207]


            Table S66: Called share and screen share by eighth of the calling score among
            the 540 listed true-foul segments (68 or 67 each; exploratory).

      Eighth    Called share    Screen share,      Screen share,         INC (of them screen,
                                report             candidate             report)
      1         0.588           0.32               0.63                  28 (12)
      2         0.821           0.16               0.28                  12 (3)
      3         0.735           0.07               0.16                  18 (1)
      4–8       0.836–0.897     0.00–0.01          0.06–0.12             7–11 each (0)



S10.6       An independent review of unlisted segments: counts and sample sizes
The design of Section 7.2 of the main text — an independent video review of the uncalled
segments the reports do not list, applying the league’s own standard without knowledge of
whether a play was listed — would bound completeness from the data. Its random sampling
needs no assumption about how the league selects plays, but its panel’s judgement does: if
the panel detects fouls more readily the more noticeable they are, as the league lists them,
it overstates completeness, and the review gives an upper bound on the share called rather
than an estimate (Section 7.2 of the main text). Broadcast footage also shows the score,
the teams and the crowd, so the panel cannot be blind to home and away or to the game
state without edited clips. A second, independent list of material misses would instead be a
two-list capture–recapture design (Chao et al., 2001; International Working Group for Disease
Monitoring and Forecasting, 1995), which needs the two lists to be independent and the chance
of being listed to be the same for every miss; both conditions are doubtful when both reviewers
select by materiality. Its frame is the 22,669 uncalled review-scope segments that carry no

                                                 96
                                                              P(called), %                                                                                calling propensity e(x)
                                         50                                                    9.6                                           50
  defender distance to the basket (ft)




                                                                                                      defender distance to the basket (ft)
                                                                                                                                                                            CC: 407 of 445         0.82
                                                                                               8.0                                                                          INC: 94 of 109
                                         40                                                                                                  40
                                                                                                                                                                                                   0.78
                                                                                               6.4
                                         30                                                                                                  30                                                    0.74

                                                                                               4.8
                                                                                                                                                                                                   0.70
                                         20                                                                                                  20
                                                                                               3.2                                                                                                 0.66

                                         10                                                                                                  10
                                                                                               1.6                                                                                                 0.62

                                          0                                                    0.0                                            0                                                    0.58
                                              0.0    0.5     1.0   1.5    2.0      2.5   3.0                                                      0.0   0.5     1.0   1.5    2.0      2.5    3.0
                                                           closest distance (ft)                                                                              closest distance (ft)



                                                    Figure S11: The calling propensity over geometry, on the review scope
                                                    (exploratory). Partial dependence over the 24,513 review-scope segments on a
                                                    grid of closest distance (0–3 ft) by the defender’s distance to the basket (0–50
                                                    ft). Left: P(called), the floor’s call rate at that geometry, in per cent. Right:
                                                    e(x) = P(called | foul, x): at each grid point every review-scope segment receives
                                                    its out-of-fold calling probability (first step) with the two features set to the
                                                    grid values, the registered single-index propensity, whose fit in the second step
                                                    is in sample, is applied to that segment, and the result is averaged — not a
                                                    refit; the surface is a model-derived partial dependence, not an independently
                                                    validated geometric effect, and the surface pools foul types: part of its gradient
                                                    is a difference between types (Tables S65 and S66). Points are the analysed
                                                    records (play level) at their segment’s geometry: circles, called true fouls (CC,
                                                    407 of 445 shown); crosses, missed fouls (INC, 94 of 109 shown); the other 38
                                                    CC and 15 INC lie outside the plotted ranges, with the defender more than 50
                                                    ft from the attacked basket — role-reversed or backcourt plays (Section S10.2).


linked record of any kind; pilot, unusable and take-linked records are already excluded. Because
such a review samples segments, the listed misses must be counted as segments too: under the
single label rule of Section S8.4, 123 listed misses label an uncalled segment of the matched
scope, the 4 behind a correct-non-call first record among them; of the other 47, 45 link to no
segment and 2 sit on called segments as call-status conflicts, none outside the scope. Of the 45
listed misses linked to no segment (Section S10.2), 24 have no segment of the pair near the
reported clock and 12 fall in a tracking hole, so they lie outside the frame; 6 have a segment of
the pair within ±6 s but outside the linking window, 5 of them uncalled, unrecorded and in
the frame; and 3 have an unresolved player name. The number K of distinct listed misses
in the frame that failed to link is therefore 5 candidate segments (the 128 in-frame INC of
Section S8.4 less the 123 labelled; each the nearest uncalled segment of the pair within ±6 s,
not checked against video), at most 9 if the 3 unresolved and the one other in-frame case also
lie in it, so K = 5–9 is a range of scenarios under candidate matching. Given κ, the unlisted
misses in the frame number H = (123 + K)(1 − κ)/κ, an identity that needs no model, and
the completeness (123 + K)/(123 + K + H) is the league’s completeness in the frame under
the single label rule, the target of Table S32; at κ = 0.6, H is 82.0 with K = 0 and 85.3 and
88.0 with K = 5 and 9. A sample can check against the reports only the fouls it draws, so it


                                                                                                     97
cannot fix K: K has to be resolved before sampling, by checking these 9 plays against video,
and the listed count in the frame is then 123 + K rather than 123. An independent review
that is to estimate YL must also first assess blind a small set of plays the league has already
assessed, to calibrate its agreement with the league’s standard. Under K = 0, a simple random
sample of n segments of the frame estimates κ with a standard error that falls with n (delta
method for κ̂ = M/(M + U p̂) with M = 123, U = 22,669 and p̂ the miss rate in the sample,
with the finite-population correction n = n0 /(1 + n0 /U ) for sampling without replacement;
Table S67). At κ = 0.6 a sample of about 1,480 segments, about 7 % of the frame, gives a
standard error of about 0.10. With K = 5 and 9 the size for a standard error of 0.10 at κ = 0.6
is 1,429 and 1,388 instead of 1,483, 4–6 % fewer; under the first-record rule (M = 119) it
would be 1,530. At the sizes for a standard error of 0.10 such a sample finds only about 2.4–5.9
unlisted misses; in 20,000 hypergeometric draws the standard deviation of κ̂ is 0.099–0.117, its
distribution is skewed upward, and at κ = 0.8 8.5 % of samples find no miss, so the interval
for κ̂ from such a review should be exact (binomial or hypergeometric), not from the delta
method. Stratifying on the calling score concentrates the unlisted misses only modestly under
the fitted single-index propensity: the top tenth of the score is expected to hold about 22 % of
them and the top fiftieth about 6 %, a two- to threefold concentration under the fitted single
index. If completeness does not fall with the score this is an upper limit on the gain; if the
call-like misses are the less listed ones it is an underestimate.
           Table S67: An independent review of the 22,669 unlisted uncalled segments
           of the review scope, in segment units, as a design example under the single
           label rule given K (here M = 123, K = 0): the unlisted missed fouls implied by
           the identity for each completeness, their rate in the frame, the simple-random-
           sample sizes for a given standard error of the completeness estimate, with the
           finite-population correction, and, at the size for a standard error of 0.10, the
           expected misses found and the standard deviation of κ̂ in 20,000 hypergeometric
           draws (exploratory); with K = 5 and 9 the size at κ = 0.6 and a standard error
           of 0.10 is 1,429 and 1,388.

  κ     Unlisted         Rate       Segments for a standard         Misses       SD of κ̂
        missed fouls                error of 0.10 / 0.05 / 0.03     found
        (segments)
  0.8   30.7             0.0014     1,741 / 5,658 / 10,886          2.4          0.099 (8.5 % of
                                                                                 samples find none)
  0.6   82.0             0.0036     1,483 / 4,959 / 9,917           5.4          0.104
  0.5   123.0            0.0054     1,091 / 3,812 / 8,152           5.9          0.109
  0.4   184.5            0.0081     681 / 2,499 / 5,803             5.5          0.117




S11      Tracking noise and simulation–extrapolation
S11.1     Positional noise
Positional noise was estimated from players who stand still by rule: in the 100 games examined,
25,259 windows of players standing at the free-throw lane before a free throw were extracted,
and the standard deviation of each player’s position was computed after removing a linear


                                                 98
trend within the window (a small residual drift of a standing player inflates this figure, so it
is an upper bound). The median detrended standard deviation is 0.039 ft (quartiles 0.019
and 0.065 ft); the standard deviation of frame-to-frame differences has a median of 0.009 ft
(quartiles 0.005 and 0.015 ft). The public positions carry almost no high-frequency noise —
they appear to be smoothed by the vendor — and the smoothing applied before differentiation
is therefore a matter of consistency rather than necessity. The error that matters for the
features is structural: the centroid is not the body, and no filtering recovers a limb.

S11.2     Simulation–extrapolation
Simulation–extrapolation (SIMEX; Cook and Stefanski, 1994) corrects for random measurement
error of known variance; it is applied here as a check on the calling model’s coefficients.
    Design. The check uses 64 games — every tenth game of the 631 in identifier order, the
same systematic sample as in Section S4.8 — with 107,390 segments per run. Independent
Gaussian noise with σ = 0.039 ft per coordinate, the median jitter of a stationary player, is
added to every position at multiples λ ∈ {0, 0.5, 1, 1.5, 2} of its variance, with two replicates
for each λ > 0. Because the observed jitter is strongly autocorrelated between adjacent frames
(a first-difference standard deviation of 0.009 ft), treating it as independent overstates the
noise of differenced quantities. At each λ every feature is recomputed from the noisy positions
— the closest distance included — and the L2 logistic regression (C = 0.1) is refitted on the
standardisation of the λ = 0 data; a quadratic in λ is then extrapolated to λ = −1.

           Table S68: SIMEX-corrected coefficients of the calling model (per standard
           deviation) against the naive coefficients on the same 64 games.

            Feature                                      Naive β   SIMEX β     Ratio
            Offensive player has the ball                0.656     0.657       1.00
            Closest centroid distance                    −0.591    −0.583      0.99
            Defender’s distance to the basket            −0.493    −0.496      1.01
            Defender’s speed, last 0.5 s                 0.331     0.289       0.87
            Matched screen candidate                     −0.264    −0.251      0.95
            Ball height                                  0.127     0.128       1.01
            Defence fouls to give                        0.123     0.116       0.94
            Defender’s speed, last 0.3 s                 −0.119    −0.072      0.60
            Closing speed before contact                 −0.114    −0.128      1.13
            Defence team fouls                           0.107     0.101       0.95
            Upward shooting motion (proxy)               0.092     0.093       1.00
            Offensive player’s speed toward the basket   0.083     0.095       1.15


    Reading. The positional features are untouched by noise of this size: possession, closest
distance, distance to the basket and ball height all have ratios between 0.99 and 1.01. The
velocity features move more, because differencing amplifies position noise — 0.87 and 0.60 for
the two defender speeds, 1.13 for the closing speed — and the two defender speeds, which are
strongly collinear, should be read together, the correction shifting weight between them rather
than removing it. Discrimination does not move: the in-sample AUC is 0.844–0.845 at every
λ. The naive coefficients are not those of Table S17 (Section S6.1), and the two are not to be
compared: the λ = 0 fit uses the 64-game subsample, a single in-sample fit at C = 0.1, the

                                                99
subsample’s standardisation, and a closest distance recomputed from the frames in every run.
Within SIMEX the coefficients are comparable, and it is the ratio column that carries the
result: measurement noise at the observed level does not drive the calling model, and the error
that could is structural — a centroid is not a limb — which no extrapolation in λ addresses.


S12      The pilot study
Before the analysis plan was written, 50 assessed contact-foul plays (20 INC, 20 CNC, 10 CC)
were drawn at random from the usable rows of the intersection, registered, and excluded from
every registered analysis. For each play an animation and a blinded court panel were produced
and reviewed with the assessment hidden; the blind notes were committed to the repository
before the key was opened. The pilot answered a gate question — is the contact visible in
the tracking at all? — and its answer, under the lead-in rule of pitfall 1 (Section S4.1), was
yes for 90 % of CC, 90 % of CNC and 75 % of INC plays. The five INC plays that could not
be located under the lead-in rule were two illegal screens (in one the named pair was 19 ft
apart at the reported time; in the other the pair was not in the tracking), a loose-ball play
and a shooting play whose minimum distances were 3.7 and 3.6 ft — just above the pilot’s 3 ft
threshold — and a personal foul with no pre-contact pair frames because of an identity-merged
track; a third illegal screen failed only the pre-declared both-sides rule.
    An exploratory look at three hand-computed features on the located plays (15 INC, 18
CNC) is recorded for completeness and carries no evidential weight: the pair’s minimum
distance was the same in both groups (median 1.4 ft in each, AUC 0.52), whereas the defending
player’s speed 0.3 s before the closest approach was lower on missed fouls (median 3.8 vs 7.8
ft/s; AUC 0.26 for INC > CNC, i.e. 0.74 in the other direction; Mann–Whitney p = 0.02). The
features were chosen after looking at the plays, the sample is small, and the role of “defending
player” is not the same across play types (Section S3.3); the observation motivated role-specific
features and nothing else. What the pilot changed in the design — lead-in-only usability rules,
clock-window anchoring, merged frames as missing, role-specific features, a wider clock window
for screens — is recorded in Sections S3.3, S3.4 and S4 and in Section 7.3 of the main text.
    Because the draw was stratified toward the rare classes, it removed about 12 % of the
usable and linked missed calls but about 2 % of the correct calls, which shifts the level of the
propensity slightly and no difference.


S13      Derived quantities from the public sources
Three public sources feed the analysis — the 2015-16 tracking release (linouk23, 2016), the
season’s play-by-play (sumitrodatta 2022; the file 2015-16_pbp.csv with SHA-256 b10a0e3f
f6870d9a7559281e910ebaed12fd244938049b7384480be64dd0d21f) and the community table
of the reports — and everything else is derived from them by the versioned data-preparation
layer, which is not part of the review package and will be identified on acceptance (Appendix
B of the main text). Table S69 lists each derived quantity, where it is used, and the validation
available for it.


                                               100
                 Table S69: Derived quantities, their use and their validation.

Quantity         Definition                       Used for         Validation

Frame index      The raw release repeats          All              Frames identical to an
and              moments across the windows       tracking-based   independent earlier
de-duplication   of neighbouring play-by-play     quantities       implementation on 5 sampled
                 events; moments are                               games; play-by-play foul table
                 de-duplicated at the entity                       identical (51,325 rows)
                 level into one 25 Hz stream
                 per game, with an index of
                 tracked and missing frames
Identity-merge   Frames on which two players      Merged frames    Prevalence ≈ 2.4 % of frames
flag             carry identical coordinates      treated as       on 7 games; no detectable
                                                  missing          association with the
                                                  (Section S4.4)   assessment around assessed
                                                                   plays (INC vs CNC odds ratio
                                                                   1.21, p = 0.49)
Clock stops      A stop is a run of frames        Feature-         Onset exact for 14 % of stops;
and              with a frozen game clock (no     window end;      estimated onset a median
whistle-onset    change between frames)           pitfall 2        0.25–0.33 s beyond the last
estimate         lasting at least 0.2 s; its                       running frame, ≤ 0.8 s for
                 onset is exact when the last                      90 %, measured on 25 games
                 running and the first frozen
                 frame are contiguous, and
                 otherwise estimated as the
                 last running frame plus the
                 clock time still to run,
                 capped at the first frozen
                 frame
Play-by-play–    Each play-by-play foul           Call labels of   Over all games, fouls anchor
tracking         assigned a tracking time,        the segments     on a stop 94.1 % of the time;
alignment of     anchored on a clock stop                          the play-by-play second minus
fouls            when one exists, with an                          the game clock at the anchor is
                 anchor quality from 4 (a                          −0.92 / −0.22 / +0.49 s at the
                 unique stop with a tracked                        5th / 50th / 95th percentiles
                 onset) through 3 (a unique                        (n = 24,757; negative because
                 stop whose onset lies in a                        the play-by-play clock is
                 tracking hole) and 2 (several                     floored to whole seconds), and
                 candidate stops; the one                          −0.80 / 0.00 / 0.00 s on
                 nearest the play-by-play                          exact-onset stops (n = 1,130);
                 second + 0.5 s is used) to 1                      detector recall by anchor
                 (game-clock match only) and                       quality 82.7 %, 58.3 %, 87.5 %
                 0 (not located)                                   and 89.0 % for levels 1, 2, 3
                                                                   and 4 (n = 1,408 / 432 /
                                                                   22,415 / 1,096; level 0 has no
                                                                   time to match)




                                                 101
 Quantity          Definition                         Used for           Validation

 Possession        Possessions tile each period;      Offence–           On running-clock frames with
 ledger            a possession starts where the      defence pairing;   a ball handler (35.8 million
                   previous one ends (period          context            frames, all 631 games), the
                   start, jump ball, inbound          features           handler’s team is the ledger
                   after a made basket or free                           offence in 97.4 %; the shooter’s
                   throw, defensive rebound,                             team is the ledger offence for
                   turnover, or an unrecorded                            99.68 % of 103,236 shot
                   change), its end is set from                          releases; possessions per game
                   the tracking anchor of the                            differ from the aligned
                   ending play-by-play event                             play-by-play estimate by
                   (shot release, control,                               +0.77 % over the season. The
                   free-throw flight, pass or                            lag at some changes of
                   clock stop, with clock-based                          possession explains part of the
                   fallbacks), and the score                             role-mismatched records
                   margin is the offence’s after                         (Section S10.2)
                   the start event
 Screen            A screener slow (below 6           Screen features    Recall on 342 usable assessed
 candidates        ft/s for at least 0.2 s) near a    only, never the    screen plays 78 % (1.5 s) /
                   defender’s path; a                 sampling frame     81 % (3 s); ≈ 85 % for screens
                   moving-screen class added          (Section S4.5);    assessed legal vs ≈ 55 % illegal
                   later                              the frame of
                                                      the follow-up’s
                                                      question B
                                                      (Section S9.4)
 Team-foul         Team fouls, penalty status         Context            Agree with the data layer’s
 state             and fouls to give at the           features           team-foul state at the window
                   window end, from the                                  end in 299 of 300 sampled
                   play-by-play                                          segments (100 called, 200
                                                                         uncalled); fouls booked exactly
                                                                         at the window end are
                                                                         counted, which affects 2.5 % of
                                                                         called segments
 Stationary        Players standing at the lane       Tracking-noise     25,259 windows in 100 games
 windows before    before a free throw                estimate
 free throws                                          (Section S11.1)
 Game-level        Archives that parse                The 631-game       636 archives: 631 parse, 4
 usability                                            set                empty, 1 unreadable


S13.1     The release package and its reproduction
The release package. On acceptance, the derived data will be released as one folder (98 MB)
with its own README and a manifest. Table S70 lists its files. Feature definitions and rule
predicates accompany the package as docs/features.md and docs/rule_predicates.md,
with the predicate thresholds in configs/rules.yaml; the registered plans are archived with
their registrations.


                                                     102
                             Table S70: Files of the release package.

 File                    Unit                          Content
 contact_               proximity segment:             keys and times, the play-by-play call
 events.parquet         1,052,162 rows, 49             label, the registered features, the rule
                        columns (listed in             predicates, the diagnostics, and the
                        MANIFEST.json), 631            out-of-fold calling probabilities of the
                        games                          logistic (p_called) and
                                                       gradient-boosting (p_gbm) models
 l2m_                    assessed play: 2,283          the linked segment, the linking path,
 alignment.parquet       rows (2015-16                 pre-play tracking coverage, the pilot /
                         contact-foul plays in         confirmatory / sensitivity-sample flags,
                         tracked games)                the league assessment and the play type
                                                       (column scenario)
 l2m_text_              listed play: 6,277 rows        play type (column scenario), text flags,
 labels.parquet         (2015-16), 196 of them         and the contacted body part of the
                        without an assessment          disadvantaged player
 models/                —                              the five fold models of the logistic model
                                                       and of the gradient-boosting model, with
                                                       library versions in the manifest
 MANIFEST.json           —                             row counts at build (1,052,162 / 2,283 /
                                                       6,277), columns, SHA-256 hashes, the
                                                       data versions (the data-preparation layer,
                                                       pinned at a fixed commit that will be
                                                       identified on acceptance; report table at
                                                       commit 330ab64a) and the code commit
                                                       at build; the package is rebuilt after the
                                                       registered runs, so the published manifest
                                                       carries the final commit


   What the package does not contain, and why. No raw tracking coordinates and
no velocity vectors: the licensing of the public 2015-16 release is unclear, so nothing that
reproduces it is redistributed; the one coordinate-like feature kept is the ball’s height at the
window end. No official’s name, identifier or token, and no official column of any kind. No
comment text and no player names: both can be rebuilt from the public reports, and only
the rule-extracted labels are included. The exclusions are enforced rather than promised: the
released columns are selected by a whitelist, and a test in the code base fails if any other
column reaches the package.
   Rebuilding from the public sources. The README gives the steps: obtain the public
tracking archives and the play-by-play and build the data-preparation layer (frames, clock
stops, play-by-play alignment, possession ledger, screen candidates); take the report table
from the community repository at the recorded commit; then run, in order, the coverage and
alignment scripts, the detection–features–linking–calling-model pipeline, the gradient-boosting
model, and the release builder. The registered analyses, the follow-up and the exploratory
checks are reproduced by the scripts named in the README, with the seeds recorded in the
registered documents (Appendix B of the main text).


                                                 103
S13.2     Verifying the registrations, the code and the outputs
Registered files and their hashes. The first registration (osf.io/sr243) archives the registra-
tion document, the frozen analysis code analysis_code.tar.gz and three lists of play identi-
fiers: confirmatory_plays.csv (1,704 plays), sensitivity_plays.csv (1,948) and pilot_
plays.csv (50); the registration states the SHA-256 of each, beginning 856eac65ccb68c22,
5ae17880ba6189cf, 6d70ae87af6bbe00 and 13a0fd8c6e9e25c7 respectively. The second reg-
istration (osf.io/hnzdc) states the SHA-256 of its frozen code, analysis_code_stage2.tar.gz,
beginning 64a241ae3f3ee552; that archive was not uploaded with the registration (Appendix
A of the main text); it is in the anonymous review package, unchanged, and will be re-
leased with the code. The full values of the two code hashes are 856eac65ccb68c220bc80ad7
7c96e2df6309f0cd496238c61c17f98c78dbfe6f (analysis_code.tar.gz, registered 2026-10-
01 at 15:15:23 UTC) and 64a241ae3f3ee552601209ef7ac5230fb33dd288b1b148c80820f55b
c9988b0e (analysis_code_stage2.tar.gz, registered 2026-10-01 at 17:25:30 UTC). Recom-
puting the SHA-256 of each archived file of the first registration reproduces every registered
value. The analysis code of the first registration is the frozen archive deposited with it. For
the second, the registration records only the SHA-256 of the frozen archive, which was not
uploaded at the time; the archive rebuilt by the export tool after registration reproduces that
checksum, is included unchanged in the anonymous review package and will be released with
the code (Appendix A of the main text). Being the registered record, it is not anonymised:
like the frozen code of the first registration, it names the data-preparation package, which is
the authors’ own and whose repository and citation will be given on acceptance.
   Software. The analysis ran in Python 3.12.10 in an environment pinned by the lock file
of the code, which was last changed on 2026-09-27, before both registrations; it pins, among
others, numpy 2.5.3, pandas 3.0.6, polars 1.44.2, pyarrow 25.0.1, scipy 1.18.1, scikit-learn
1.9.1, statsmodels 0.15.0 and matplotlib 3.11.2, and the data-preparation layer, pinned at a
fixed commit that will be identified on acceptance; the lock file in the review package was
regenerated without that layer. The random seeds are fixed in the scripts that draw. The
analysis ran on one computer, on the CPU only: an Intel Core Ultra 7 155H (16 cores, 22
threads) with 15.5 GB of memory, under Windows 11 Pro.
   Frozen archives and the release archive. Three code archives are distinguished.
analysis_code.tar.gz is the frozen code of the first registration and analysis_code_
stage2.tar.gz the frozen code recorded by the second; their hashes are those above. The
release archive is a later export of the same code by the same export tool. It is published on
acceptance, with the derived data and its own SHA-256. We compared the release archive file
by file with the two frozen archives. Every module under src/ and every registered analysis
script is identical up to the rewrites the export tool applies to every public export. Three scripts
contain changes to figure layout or labels: make_figures.py and make_results_package.py,
which also gain a redraw option, and the exploratory explore_selection.py. The exploratory
script additionally includes a coverage summary. The data-preparation dependency points to
the pinned commit rather than a sibling folder. The release archive also adds the exploratory
scripts run after the registrations, the lock file, the provenance file and the documentation.


                                                104
The frozen archives remain verifiable by their hashes.
   The anonymous review package. An anonymous review package has been made
available to the journal’s referees. It contains the derived tables (without tracking coordinates
or referee identifiers), the analysis code with its lock file, and a provenance table. PROVE-
NANCE.csv has a row for every table and figure whose caption cites a computed result: Tables
1–6 and Figures 1–3, Tables S3–S7 and S9–S73, and the supplement figures, with one row
for numbers in the running text; Tables S1, S2, S8 and S20 define terms or list sources. The
linkage counts of Table 1, Tables S5 and S9, the post-contact part of Table S61, Table S68
and Figure S1 need the tracking frames or the report text and are included as code only, as
are parts of Tables S7, S10, S11, S12 and S69; Table S6 is a manual annotation of the report
text; Table S71 and Figure S12 need the public report table. Upstream of the derived tables,
contact detection and the features, the linkage of the report rows, the role correction and the
pilot are code only. The package’s README explains the numbering of the scripts, which
follows the order of the checks, and the five data tags.
   From each table and figure to its scripts. The file PROVENANCE.csv, in the review
package and released with the code, lists, for each table and figure with computed numbers,
the result files, the scripts that compute them and their fixed seeds. The tables of definitions
draw on no result file.

S13.3    Licences, redistribution and officials
Licence and credit. The table of reports is taken from the community repository atlhawksfanatic/
L2M at commit 330ab64a, under the MIT License (Copyright (c) 2019 atlhawksfanatic), which
covers that repository’s own work, not the league’s documents. The NBA publishes the reports,
and the play-by-play is credited to NBA.com. We quote the reports’ comments as public league
documents. We redistribute the report rows without their comment text, under the MIT
License of their source, whose notice is included with the packages; we redistribute neither the
reports themselves nor the public tracking release. The play-by-play subset in the packages
holds only the fouls of the periods a report covers, from the public file cited in the supplement
(Section S13.1); its repository states no licence, and the underlying data are published by the
NBA.
   Officials and linkage. The release adds no official-level information to what is public,
and we estimate and report no official-level quantity. A segment row is keyed by game and
time; joined to the public play-by-play, which names each game’s officials, any call can be
attributed to a crew, as it can from the public record without this release, which contains
no per-official rate, token or flag. We retain the segment keys, without which the alignment
cannot be reproduced; whether the public release coarsens them is decided on acceptance.




                                              105
S14      The reports across seasons and within 2015-16
S14.1    Across seasons
Using the text of the reports alone, the 2015-16 regular season is compared with every regular
season from 2014-15 (March–April 2015 only) to 2024-25, restricting to contact fouls and
removing take fouls and unassessed plays; the play type and body-part flags were tuned on the
2015-16 wording and are not validated for other seasons, so the last two columns of Table S71
are indicative. Section 7.1 of the main text draws the conclusions.




             Figure S12: The reports across regular seasons, contact fouls only (take fouls
             and unassessed plays removed). Left: the shares of correct non-calls and correct
             calls among assessed contact fouls, and the raw calling propensity CC/(CC +
             INC). Right: assessed contact fouls per game and listed missed calls (INC) per
             game. The dashed line marks 2015-16, the season with public tracking; 2014-15
             covers March–April 2015 only. The growth of the review after 2016-17 is a
             growth in correct non-calls; the raw propensity of listed true fouls to be called
             stays within 0.66–0.87.


   The raw propensity in this table is the uncorrected CC/(CC + INC) of each season’s listed
true fouls; it inherits the completeness of each season’s listing and is comparable across seasons
only if that completeness is, which the growth of the review through non-calls gives no reason
to assume.

S14.2    Within 2015-16: the intersection games, the other report games, and
         the months
The 223 intersection games — report games with a non-empty tracking archive, played between
2015-10-27 and 2016-01-23 — are compared with the season’s other 187 report games on listed
contact-foul rows of the reports, take fouls removed, with 95 % intervals for the differences
from a game-level bootstrap (Table S72). The other games list more plays and more missed
calls per game and have a lower called share among listed true fouls and a higher missed-call
share among listed non-calls. The 25 other games played in the same months without usable
tracking (all but one in January: games after 23 January and January games without a usable


                                                   106
                          Table S71: Assessed contact fouls in the reports by regular season. ê = CC /
                          (CC + INC), the raw calling propensity of the listed true fouls.

      Season      Games   Rows per   Share CC    Share       Share INC    Share IC    INC per     ê      Screen   Body part
                          game                   CNC                                  game                share    named
                                                                                                                   (true
                                                                                                                   fouls)
      2014-15     113     9.3        0.305       0.566       0.114        0.015       1.05        0.73    0.155    0.44
      (Mar–Apr)
      2015-16     410     11.2       0.245       0.646       0.089        0.020       0.99        0.73    0.195    0.50




107
      2016-17     403     12.1       0.176       0.755       0.064        0.006       0.77        0.73    0.200    0.47
      2017-18     452     17.0       0.114       0.830       0.049        0.006       0.84        0.70    0.197    0.54
      2018-19     424     19.6       0.108       0.829       0.056        0.007       1.09        0.66    0.212    0.52
      2019-20     369     17.0       0.125       0.816       0.051        0.008       0.86        0.71    0.188    0.60
      2020-21     380     16.0       0.128       0.824       0.037        0.011       0.60        0.78    0.144    0.69
      2021-22     413     15.6       0.131       0.808       0.052        0.009       0.81        0.72    0.154    0.70
      2022-23     442     19.3       0.128       0.829       0.038        0.005       0.72        0.77    0.110    0.71
      2023-24     385     15.6       0.141       0.815       0.036        0.007       0.56        0.80    0.124    0.72
      2024-25     391     13.1       0.169       0.799       0.025        0.007       0.33        0.87    0.113    0.71
archive) resemble the intersection, and the 162 played from February 2016 on do not, so the
difference appears to be one of calendar: by month (Table S73), the listed missed calls per
game rise from 0.27 in October (11 games) and 0.69–0.85 in November to January to 1.0–1.7
from February to April, and the called share CC/(CC + INC) falls from 0.91 and 0.77–0.79 to
0.60–0.75. The correct calls per game, a measure of calling that does not depend on the listing
of non-calls because every call is listed, show no trend across the months (2.28 in November,
3.23 in January, 2.55 in March; 2.3–3.2 throughout). That does not show that the propensity
to call was constant, since the number and mix of fouls may change, so the listed missed calls
per correct call measure the listing only if it was: 0.10 in October, 0.26–0.30 from November to
January, and 0.34 in February, 0.66 in March and 0.48 in April. Three changes fit the rise, and
the reports cannot separate them: a more inclusive listing of missed calls; a stricter grading of
the listed non-calls, with more of them graded as missed — after January the correct non-calls
per game changed little (7.8 in January, 7.5–8.8 from February to April) while the missed
calls rose from 0.85 to 1.0–1.7; or a change in calling. Per correct call, the listing of all 248
October–January report games is 0.579 times that of February–April and 0.424 times that of
March; that of the 223 intersection games, to whose counts the conditional scenario applies, is
0.597 [0.447, 0.765] and 0.438 [0.321, 0.625] times. Per game the intersection lists about 0.56
times the missed calls of the games from February on (Table S72). Section 6 of the main text
reports these per-correct-call ratios, and the conditional scenario of Section S10.1 gives what
follows if propensity and grading standard did not change and the later listing was complete:
the share called is then at most the later reports’ called share, 0.675 [0.632, 0.713] against
February–April and 0.604 [0.542, 0.673] against March. The listing of correct non-calls grew
within the analysed window, from 3.1 per game in October and 5.9 in November to 7.8 in
January, and was flat afterwards, so the analyses that condition on correct non-calls pool
months whose listing of them differs about 2.5-fold. Section 6 of the main text draws the
consequences: every estimate that joins the tracking to the reports refers to the reports of
October to January, on which each is computed; a completeness that differs between months
leaves the slope and the differences untouched only if the months’ score distributions are alike,
and month fixed effects leave the slope at 0.389 [0.224, 0.582] and the share called at 0.792
(exploratory), whereas a change in officiating or a month-dependent completeness gradient
could move them; and the conditional scenario of Section S10.1 applies only to a more inclusive
later listing, with propensity and grading standard unchanged — under a stricter later grading
the two periods do not share an outcome.
   Month fixed effects and month groups. A completeness that is uniform within each
month leaves the slope and the differences untouched only within that month: if completeness
differs between months and the months’ score distributions differ too, the completeness of the
pooled sample varies with the score. With month fixed effects the slope is 0.389 [0.224, 0.582]
against the pooled 0.390, the home coefficient −0.056 against −0.061, and the share of true fouls
called 0.792 against 0.791, and the mean calling score of the listed true fouls is −2.87, −3.12,
−2.94 and −3.05 from October to January: within October–January, the months’ composition
does not move these results (exploratory). A change in officiating, or a completeness gradient
that differs by month, could still change them. The propensity slope shows no detectable


                                              108
change between month groups — 0.250 [−0.039, 0.547] in the October–November games (177
listed true fouls) and 0.466 [0.273, 0.685] in the December–January games (363), a difference
of 0.216 [−0.148, 0.565] — on intervals too wide to exclude a sizeable one (exploratory).

            Table S72: The 223 intersection games against the season’s other 187 report
            games (listed contact-foul rows, take fouls removed): per-game counts and
            shares, with the difference (other minus intersection) and its 95 % interval.

   Quantity                      Intersection   Other         Difference        Other,        Other,
                                 (223           report        [95 % CI]         before        from
                                 games)         games                           February      February
                                                (187)                           (25)          (162)
   Assessed plays per game       10.24          12.27         +2.03 [0.64,      11.92         12.32
                                                              3.50]
   Listed missed calls (INC)     0.76           1.26          +0.50 [0.25,      0.60          1.36
   per game                                                   0.76]
   Correct non-calls (CNC)       6.61           7.91          —                 8.00          7.90
   per game
   Called share of listed true   0.777          0.693         −0.084            0.830         0.675
   fouls, CC/(CC + INC)                                       [−0.131,
                                                              −0.034]
   Accuracy of calls,            0.926          0.920         —                 0.880         0.927
   CC/(CC + IC)
   Missed-call share of listed   0.103          0.138         +0.034 [0.011,    0.070         0.147
   non-calls, INC/(INC +                                      0.058]
   CNC)




S15       References
References are listed in the main paper. The typeset supplement carries, after this section, the
entries for the works it cites, drawn from the same reference list as the main paper.


References
Abramitzky, R., Einav, L., Kolkowitz, S., and Mill, R. (2012). On the optimality of line call challenges in
  professional tennis. International Economic Review, 53:939–963.
Alonzo, T. A. and Pepe, M. S. (2005). Assessing accuracy of a continuous screening test in the presence
  of verification bias. Journal of the Royal Statistical Society: Series C (Applied Statistics), 54:173–190.
  https://doi.org/10.1111/j.1467-9876.2005.00477.x.
Arnold, D., Dobbie, W., and Hull, P. (2022). Measuring racial discrimination in bail decisions. American
  Economic Review, 112:2992–3038. https://doi.org/10.1257/aer.20201653.
atlhawksfanatic (2025). L2M: Last two minute report data from the NBA. GitHub repository, https:
   //github.com/atlhawksfanatic/L2M; file 1-tidy/L2M/L2M_stats_nba.csv at commit 330ab64a. Accessed
   2026-09-25. LICENSE at that commit: MIT License, Copyright (c) 2019 atlhawksfanatic. The original reports
   are published by the NBA.
Begg, C. B. and Greenes, R. A. (1983). Assessment of diagnostic tests when disease verification is subject to
  selection bias. Biometrics, 39:207–215. https://doi.org/10.2307/2530820.
Bekker, J. and Davis, J. (2020). Learning from positive and unlabeled data: a survey. Machine Learning,
  109:719–760. https://doi.org/10.1007/s10994-020-05877-5.



                                                    109
                                Table S73: All 410 report games of 2015-16 by month (listed contact-foul rows,
                                take fouls removed). Games with usable tracking: all 11 of October, 80 of 81 in
                                November, all 82 of December and 50 of 74 in January; none from February on.

      Month     Games   Listed plays    CC per       INC per      CNC per      INC/CC      CC/(CC +        CC/(CC +   INC/(INC +
                        per game        game         game         game                     INC)            IC)        CNC)
      2015-10   11      6.64            2.82         0.27         3.09         0.097       0.912           0.861      0.081




110
      2015-11   81      9.02            2.28         0.69         5.85         0.303       0.768           0.920      0.106
      2015-12   82      10.66           2.55         0.77         7.17         0.301       0.768           0.937      0.097
      2016-01   74      12.20           3.23         0.85         7.82         0.264       0.791           0.916      0.098
      2016-02   68      11.75           3.00         1.01         7.49         0.338       0.747           0.923      0.119
      2016-03   65      12.31           2.55         1.68         7.92         0.657       0.604           0.943      0.175
      2016-04   29      13.69           3.07         1.48         8.83         0.483       0.674           0.908      0.144
Bekker, J., Robberechts, P., and Davis, J. (2019). Beyond the selected completely at random assumption for
  learning from positive and unlabeled data. In Machine Learning and Knowledge Discovery in Databases
  (ECML PKDD 2019), volume 11907 of Lecture Notes in Computer Science, pages 71–85. Springer. Part II.
  https://doi.org/10.1007/978-3-030-46147-8_5.
Belasen, A. R., Belasen, A. T., and Olbrecht, A. M. (2025). With the game on the (betting) line: NBA referee
  performance in the last two minutes. Journal of Sports Economics, 26:913–935. https://doi.org/10.1177/15
  270025251369447.
Breslow, N. E. and Cain, K. C. (1988). Logistic regression for two-stage case-control data. Biometrika, 75:11–20.
  https://doi.org/10.2307/2336429.
Chan, D. C., Gentzkow, M., and Yu, C. (2022). Selection with variation in diagnostic skill: evidence from
  radiologists. Quarterly Journal of Economics, 137:729–783. https://doi.org/10.1093/qje/qjab048.
Chao, A., Tsay, P. K., Lin, S. H., Shau, W. Y., and Chao, D. Y. (2001). The applications of capture-recapture
  models to epidemiological data. Statistics in Medicine, 20:3123–3157. https://doi.org/10.1002/sim.996.
Cook, J. R. and Stefanski, L. A. (1994). Simulation-extrapolation estimation in parametric measurement error
  models. Journal of the American Statistical Association, 89:1314–1328. https://doi.org/10.1080/01621459.1
  994.10476871.
Day, N. E. (1985). Estimating the sensitivity of a screening test. Journal of Epidemiology and Community
  Health, 39:364–366. https://doi.org/10.1136/jech.39.4.364.
Deutscher, C. (2015). No referee bias in the NBA: New evidence with leagues’ assessment data. Journal of
  Sports Analytics, 1:91–96. https://doi.org/10.3233/JSA-150012.
Elkan, C. and Noto, K. (2008). Learning classifiers from only positive and unlabeled data. In Proceedings of the
  14th ACM SIGKDD International Conference on Knowledge Discovery and Data Mining, pages 213–220.
  https://doi.org/10.1145/1401890.1401920.
Fluss, R., Reiser, B., Faraggi, D., and Rotnitzky, A. (2009). Estimation of the ROC curve under verification
  bias. Biometrical Journal, 51:475–490. https://doi.org/10.1002/bimj.200800128.
Gerych, W., Hartvigsen, T., Buquicchio, L., Agu, E., and Rundensteiner, E. (2022). Recovering the propensity
  score from biased positive unlabeled data. Proceedings of the AAAI Conference on Artificial Intelligence,
  36:6694–6702. https://doi.org/10.1609/aaai.v36i6.20624.
Gong, H. (2022). The effect of the crowd on home bias: Evidence from NBA games during the COVID-19
  pandemic. Journal of Sports Economics, 23:950–975. https://doi.org/10.1177/15270025211073337.
Henderson, P., Chugg, B., Anderson, B., Altenburger, K., Turk, A., Guyton, J., Goldin, J., and Ho, D. E.
  (2023). Integrating reward maximization and population estimation: sequential decision-making for Internal
  Revenue Service audit selection. Proceedings of the AAAI Conference on Artificial Intelligence, 37:5087–5095.
  https://doi.org/10.1609/aaai.v37i4.25637.
Hendrycks, D., Mazeika, M., Wilson, D., and Gimpel, K. (2018). Using trusted data to train deep networks on
  labels corrupted by severe noise. In Advances in Neural Information Processing Systems 31. arXiv:1802.05300.
Imbens, G. W. and Manski, C. F. (2004). Confidence intervals for partially identified parameters. Econometrica,
  72:1845–1857. https://doi.org/10.1111/j.1468-0262.2004.00555.x.
International Working Group for Disease Monitoring and Forecasting (1995). Capture-recapture and multiple-
   record systems estimation I: history and theoretical development. American Journal of Epidemiology,
   142:1047–1058.
Kapoor, S. and Narayanan, A. (2023). Leakage and the reproducibility crisis in machine-learning-based science.
  Patterns, page 100804. https://doi.org/10.1016/j.patter.2023.100804.
Kato, M., Teshima, T., and Honda, J. (2019). Learning from positive and unlabeled data with a selection bias.
  In International Conference on Learning Representations (ICLR).
Kaufman, S., Rosset, S., Perlich, C., and Stitelman, O. (2012). Leakage in data mining: formulation, detection,
  and avoidance. ACM Transactions on Knowledge Discovery from Data, 6. https://doi.org/10.1145/2382577.
  2382579.
Keshri, S., Oh, M.-h., Zhang, S., and Iyengar, G. (2019). Automatic event detection in basketball using




                                                      111
  HMM with energy based defensive assignment. Journal of Quantitative Analysis in Sports, 15:141–153.
  https://doi.org/10.1515/jqas-2017-0126.
Kim, J. W. and King, B. G. (2014). Seeing stars: Matthew effects and status bias in Major League Baseball
  umpiring. Management Science, 60:2619–2644. https://doi.org/10.1287/mnsc.2014.1967.
Kleinberg, J., Lakkaraju, H., Leskovec, J., Ludwig, J., and Mullainathan, S. (2018). Human decisions and
  machine predictions. Quarterly Journal of Economics, 133:237–293. https://doi.org/10.1093/qje/qjx032.
Kosinski, A. S. and Barnhart, H. X. (2003a). Accounting for nonignorable verification bias in assessment of
  diagnostic tests. Biometrics, 59:163–171. https://doi.org/10.1111/1541-0420.00019.
Kosinski, A. S. and Barnhart, H. X. (2003b). A global sensitivity analysis of performance of a medical diagnostic
  test when verification bias is present. Statistics in Medicine, 22:2711–2721. https://doi.org/10.1002/sim.1517.
Lakkaraju, H., Kleinberg, J., Leskovec, J., Ludwig, J., and Mullainathan, S. (2017). The selective labels
  problem: Evaluating algorithmic predictions in the presence of unobservables. In Proceedings of the
  23rd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining, pages 275–284.
  https://doi.org/10.1145/3097983.3098066.
Lange, J., Zhao, Y., Gogebakan, K. C., Olivas-Martinez, A., Ryser, M. D., Gard, C. C., and Etzioni, R. (2023).
  Test sensitivity in a prospective cancer screening program: a critique of a common proxy measure. Statistical
  Methods in Medical Research, 32:1053–1063. https://doi.org/10.1177/09622802221142529.
linouk23 (2016). NBA-Player-Movements. Data repository, GitHub, https://github.com/linouk23/NBA-Pla
   yer-Movements; directory data/2016.NBA.Raw.SportVU.Game.Logs (636 archives of the 2015-16 SportVU
   logs) at commit f7d4cf2c (19 September 2016). Accessed 2026-09-25. No licence is stated in the repository.
Liu, D. and Zhou, X.-H. (2010). A model for adjusting for nonignorable verification bias in estimation of the
  ROC curve and its area with likelihood-based approach. Biometrics, 66:1119–1128. https://doi.org/10.1111/
  j.1541-0420.2010.01397.x.
Manski, C. F. (2003). Partial Identification of Probability Distributions. Springer.
Manski, C. F. and Molinari, F. (2021). Estimating the COVID-19 infection rate: anatomy of an inference
 problem. Journal of Econometrics, 220:181–192. https://doi.org/10.1016/j.jeconom.2020.04.041.
Mocan, N. and Osborne-Christenson, E. (2024). In-group favoritism and peer effects in wrongful acquittals:
 National Basketball Association referees as judges. Journal of Law and Economics, 67:731–766. https:
 //doi.org/10.1086/731740.
Moskowitz, T. J. and Wertheim, L. J. (2011). Scorecasting: The Hidden Influences Behind How Sports Are
 Played and Games Are Won. Crown Archetype, New York.
Mullainathan, S. and Obermeyer, Z. (2022). Diagnosing physician error: a machine learning approach to
 low-value health care. Quarterly Journal of Economics, 137:679–727. https://doi.org/10.1093/qje/qjab046.
National Basketball Association (2015). Official Rules of the National Basketball Association 2015–2016.
  https://ak-static-int.nba.com/wp-content/uploads/sites/3/2015/12/2015-16-NBA-Rule-Book.pdf. Edition
  stamp “10-01-2015, 10-02-2015, v1 10-21, v4 10-23, v5: 11-16 and 11-17”. Accessed 2026-10-10. Cited by rule,
  section and page.
Neyman, J. (1938). Contribution to the theory of sampling human populations. Journal of the American
  Statistical Association, 33:101–116. https://doi.org/10.1080/01621459.1938.10503378.
Parsons, C. A., Sulaeman, J., Yates, M. C., and Hamermesh, D. S. (2011). Strike three: discrimination, incentives,
  and evaluation. American Economic Review, 101:1410–1435. https://doi.org/10.1257/aer.101.4.1410.
Pelechrinis, K. (2023). Quantifying implicit biases in refereeing using NBA referees as a testbed. Scientific
  Reports, 13:4664. https://doi.org/10.1038/s41598-023-31799-y.
Pepe, M. S. (2003). The Statistical Evaluation of Medical Tests for Classification and Prediction. Oxford
  University Press.
Pepe, M. S. and Alonzo, T. A. (2001). Comparing disease screening tests when true disease status is ascertained
  only for screen positives. Biostatistics, 2:249–260. https://doi.org/10.1093/biostatistics/2.3.249.
Price, J., Remer, M., and Stone, D. F. (2012). Subperfect game: Profitable biases of NBA referees. Journal of
  Economics & Management Strategy, 21:271–300. https://doi.org/10.1111/j.1530-9134.2011.00325.x.




                                                      112
Price, J. and Wolfers, J. (2010). Racial discrimination among NBA referees. Quarterly Journal of Economics,
  125:1859–1887. https://doi.org/10.1162/qjec.2010.125.4.1859.
Rambachan, A. (2024). Identifying prediction mistakes in observational data. Quarterly Journal of Economics,
  139:1665–1711. https://doi.org/10.1093/qje/qjae013.
Rambachan, A., Coston, A., and Kennedy, E. H. (2026). Robust design and evaluation of predictive algorithms
  under unobserved confounding. Review of Economics and Statistics. Published online; arXiv:2212.09844.
  https://doi.org/10.1162/rest.a.1815.
Rodenberg, R. (2011). Perception ̸= reality: Analyzing specific allegations of NBA referee bias. Journal of
  Quantitative Analysis in Sports, 7. Article 8. https://doi.org/10.2202/1559-0410.1326.
Rotnitzky, A., Faraggi, D., and Schisterman, E. (2006). Doubly robust estimation of the area under the
  receiver-operating characteristic curve in the presence of verification bias. Journal of the American Statistical
  Association, 101:1276–1288. https://doi.org/10.1198/016214505000001339.
Sabag, E., Morgulev, E., Raphaeli, M., and Bar-Eli, M. (2026). Teamwork among NBA referees: An analysis of
  three-person officiating mechanics and decision-making accuracy. International Journal of Sports Science &
  Coaching. Advance online publication, 2026-01-27. https://doi.org/10.1177/17479541251414618.
Scharfstein, D. O., Rotnitzky, A., and Robins, J. M. (1999). Adjusting for nonignorable drop-out using
  semiparametric nonresponse models. Journal of the American Statistical Association, 94:1096–1120.
Schatzkin, A., Connor, R. J., Taylor, P. R., and Bunnag, B. (1987). Comparing new and old screening tests
  when a reference procedure cannot be performed on all screenees: example of automated cytometry for early
  detection of cervical cancer. American Journal of Epidemiology, 125:672–678.
Spitz, J., Wagemans, J., Memmert, D., Williams, A. M., and Helsen, W. F. (2021). Video assistant referees
  (VAR): the impact of technology on decision making in association football referees. Journal of Sports
  Sciences, 39:147–153. https://doi.org/10.1080/02640414.2020.1809163.
Stoye, J. (2022). Bounding infection prevalence by bounding selectivity and accuracy of tests: with application
   to early COVID-19. The Econometrics Journal, 25:1–14. https://doi.org/10.1093/ectj/utab024.
sumitrodatta (2022). nba-alt-awards. GitHub repository, https://github.com/sumitrodatta/nba-alt-awards;
  file Historical/PBP Data/2015-16_pbp.csv (2015-16 NBA play-by-play, 1,230 games) at commit 95de210f
  (18 April 2022). Accessed 2026-09-25. No licence is stated in the repository; the underlying play-by-play is
  NBA.com’s. The SHA-256 of the file is given in the supplement (Section S13).
Terner, Z. and Franks, A. (2021). Modeling player and team performance in basketball. Annual Review of
  Statistics and Its Application, 8:1–23. https://doi.org/10.1146/annurev-statistics-040720-015536.
Thomas, E. G., Peskoe, S. B., and Spiegelman, D. (2018). Prevalence estimation when disease status is verified
  only among test positives: applications in HIV screening programs. Statistics in Medicine, 37:1101–1114.
  https://doi.org/10.1002/sim.7568.
Tu, S. (2026). Incorrect non-call risk and review priority in NBA Last Two Minute reports. Applied and
  Computational Engineering, 246:199–209. https://doi.org/10.54254/2755-2721/2026.36459.
van Bommel, M. and Bornn, L. (2017). Adjusting for scorekeeper bias in NBA box scores. Data Mining and
  Knowledge Discovery, 31. https://doi.org/10.1007/s10618-017-0497-y.
van den Akker, O., Weston, S., Campbell, L., Chopik, B., Damian, R., Davis-Kean, P., Hall, A., Kosie, J., Kruse,
  E., Olsen, J., Ritchie, S., Valentine, K. D., van ’t Veer, A., and Bakker, M. (2021). Preregistration of secondary
  data analysis: a template and tutorial. Meta-Psychology, 5. https://doi.org/10.15626/MP.2020.2625.
Vansteelandt, S., Goetghebeur, E., Kenward, M. G., and Molenberghs, G. (2006). Ignorance and uncertainty
  regions as inferential tools in a sensitivity analysis. Statistica Sinica, 16:953–979.
Ward, G., Hastie, T., Barry, S., Elith, J., and Leathwick, J. R. (2009). Presence-only data and the EM algorithm.
 Biometrics, 65:554–563. https://doi.org/10.1111/j.1541-0420.2008.01116.x.
Xu, J., Zhao, G., Yin, S., Zhou, W., and Peng, Y. (2024). FineSports: a multi-person hierarchical sports video
  dataset for fine-grained action understanding. In Proceedings of the IEEE/CVF Conference on Computer
 Vision and Pattern Recognition, pages 21773–21782.
Zhou, X.-H. (1998). Correcting for verification bias in studies of a diagnostic test’s accuracy. Statistical Methods
  in Medical Research, 7:337–353. https://doi.org/10.1191/096228098676485370.



                                                       113
