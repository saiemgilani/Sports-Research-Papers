<!-- source: library/preprints/arXiv/2026/2026 - NRCD An Open Database of Collegiate Running with Unified Performance Standardization - Karr et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.14776 -->
<!-- authors: Jonathan A. Karr, Ryan M. Fryer, Ben Darden, Nicholas Pell, Kayla Ambrose, Evan Hall, Ramzi K. Bualuan, Nitesh V. Chawla -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-26; equations, tables and figures are NOT preserved - consult the PDF for those -->

# NRCD: An Open Database of Collegiate Running with Unified Performance Standardization

                                            NRCD: An Open Database of Collegiate Running with Unified
                                                         Performance Standardization
                                                       Jonathan A. Karr Jr                                           Ryan M. Fryer                                    Ben Darden
                                                        jkarr@nd.edu                                           jpv8cu@virginia.edu                               bdarden1205@vt.edu
                                             nationalrunningclubdatabase@gmail.com                           University of Notre Dame                                Virginia Tech
                                                   University of Notre Dame                                  Notre Dame, Indiana, USA                          Blacksburg, Virginia, USA
                                                  Notre Dame, Indiana, USA                                     University of Virginia
                                               National Running Club Database                               Charlottesville, Virginia, USA
                                                        Michigan, USA
arXiv:2608.14776v2 [cs.LG] 26 Aug 2026




                                                            Nicholas Pell                                           Kayla Ambrose                                      Evan Hall
                                                     npell@alumni.unc.edu                                     kambrose@alumni.nd.edu                           ehall9@alumni.nd.edu
                                                 University of North Carolina at                              University of Notre Dame                        University of Notre Dame
                                                           Chapel Hill                                        Notre Dame, Indiana, USA                        Notre Dame, Indiana, USA
                                                Chapel Hill, North Carolina, USA

                                                                                     Ramzi K. Bualuan                                    Nitesh V. Chawla
                                                                                      rbualuan@nd.edu                                     nchawla@nd.edu
                                                                                  University of Notre Dame                            University of Notre Dame
                                                                                  Notre Dame, Indiana, USA                            Notre Dame, Indiana, USA
                                         Abstract                                                                                CCS Concepts
                                         Collegiate running in the United States generates thousands of                          • Information systems → Data mining; • Applied computing
                                         race results annually in cross country and track and field, yet no                      → Health informatics.
                                         large-scale dataset has been publicly available for research. Exist-
                                         ing websites such as Athletic.net, MileSplit, and TFRRS host results                    Keywords
                                         but do not support bulk download, restricting prior analyses to                         sports analytics, running, performance standardization, longitudi-
                                         ~500 performances, often skewing studies toward male athletes. We                       nal modeling, community-contributed data, collegiate athletics
                                         introduce the National Running Club Database (NRCD), the
                                                                                                                                 ACM Reference Format:
                                         first openly available collegiate running dataset at scale: 143,868
                                                                                                                                 Jonathan A. Karr Jr, Ryan M. Fryer, Ben Darden, Nicholas Pell, Kayla Am-
                                         approved performances from 31,351 athletes across 1,423 meets                           brose, Evan Hall, Ramzi K. Bualuan, and Nitesh V. Chawla. 2026. NRCD:
                                         in four sports (cross country (XC), indoor and outdoor track, and                       An Open Database of Collegiate Running with Unified Performance Stan-
                                         road races), 36.2% women, spanning 2003-2026. Meets from August                         dardization. In Proceedings of the 35th ACM International Conference on
                                         2023 onward carry comprehensive course distance, elevation gain                         Information and Knowledge Management (CIKM ’26), November 07–11, 2026,
                                         and loss, weather at race time, and track venue metadata (99.9%                         Rome, Italy. ACM, New York, NY, USA, 15 pages. https://doi.org/10.1145/37
                                         of XC rows with weather fields). NRCD is community-governed                             99682.3840211
                                         through open submission and expert approval and is maintained
                                         as a live database whose meet volume has grown yearly. We re-                           Dataset with Datasheet: https://zenodo.org/records/22077479
                                         lease a unified performance standardization framework that opera-                       Code: https://github.com/National-Running-Club-Database/data_
                                         tionalizes established distance, elevation, and heat adjustments in                     paper
                                         one pipeline; XC-only validation; heat is a Hadley-band heuristic.                      Package: https://pypi.org/project/nrcd/
                                         We recommend gender-stratified modeling. On XC, full stan-                              GitHub for Python package: https://github.com/National-Running-
                                         dardization lowers median within-athlete cross-meet variability by                      Club-Database/nrcd
                                         51.1% (women) and 35.4% (men) versus raw times. We release the                          Website: https://www.nationalrunningclubdatabase.com
                                         dataset and pipeline with a Python package ‘nrcd’ under FAIR prin-
                                         ciples, supporting longitudinal athlete modeling, environmental-                        1    Introduction
                                         confounder studies, and gender-equity research in collegiate sport.                     Collegiate distance running is organized across World Athletics,
                                                                                                                                 NCAA, NAIA, NJCAA, and club bodies including the National In-
                                                                                                                                 tercollegiate Running Club Association (NIRCA) [49]. Officiated
                                                                                                                                 competition in NIRCA ranges from NCAA Division I-caliber perfor-
                                         This work is licensed under a Creative Commons Attribution 4.0 International License.   mances to times of community 5K road races, so an open resource
                                         CIKM ’26, Rome, Italy                                                                   must serve a full band of runners rather than a single subfield or abil-
                                         © 2026 Copyright held by the owner/author(s).
                                         ACM ISBN 979-8-4007-2539-5/2026/11                                                      ity tier. Thousands of results are published annually on Athletic.net,
                                         https://doi.org/10.1145/3799682.3840211                                                 MileSplit, and TFRRS [2, 42, 73], yet none of these platforms support

CIKM ’26, November 07–11, 2026, Rome, Italy                                                                                                              Karr et al.


bulk relational export. Prior open analyses of running performance                       Sport                Results       Athletes†      Meets
have therefore relied on hand-curated samples of a few hundred                           Cross Country            75,489        23,565         546
records [43], with documented male skew [1, 32, 70]. A separate                          Indoor Track             29,595         9,657         348
barrier is comparability: cross country courses differ in measured                       Outdoor Track            36,598         9,976         469
distance, terrain, and weather; track meets differ in surface, bank-                     Road Race                 2,186         1,630          60
ing, and venue altitude; road races vary in distance and conditions.                     Total               143,868            31,351        1,423
Adjustment formulas exist in coaching and biomechanics litera-
ture [61, 39, 15, 24] but have not been operationalized at scale in a                            Table 1: Results by sport
single public collegiate corpus.                                        † Each Athletes cell counts distinct ids. Sport rows are not summable: 31.2% of athletes
   NRCD enables information-retrieval and data-mining research                                              are multi-sport.
that access constraints have blocked: longitudinal athlete modeling
across seasons, benchmarking nonlinear predictors [62, 13], fair-        Sport            Era             Results Athletes† Weather (%) Alt. (%) Course (%)
ness analysis across environmental confounders, and reproducible         Cross Country    historical       52,129      17,865          27.2       97.8         3.0
sports-informatics benchmarks. The resource pairs a public dataset       Cross Country    comprehensive    23,360       7,056          99.9      100.0        38.5
of NIRCA athletes, a validated conversion formula, a pip-installable     Indoor Track     historical       11,386       5,118            —       100.0          —
                                                                         Indoor Track     comprehensive    18,209       5,174            —        99.4          —
‘nrcd’ Python package, and a live, moderated, contributed website        Outdoor Track    historical       13,399       5,098           0.0      100.0          —
on https://www.nationalrunningclubdatabase.com, addressing               Outdoor Track    comprehensive    23,199       5,665          35.0       99.9          —
                                                                         Road Race        historical        1,332       1,047          93.4      100.0        52.9
future sustainability. By supporting equitable participation research    Road Race        comprehensive       854         612         100.0      100.0        33.4
and evidence on training and competition under environmental            Table 2: Total coverage by sport and era (Alt. = altitude,
stress, NRCD aligns with UN SDG 5 (Gender Equality) and UN SDG          Course = gain/loss and/or short/long course details)
3 (Good Health and Well-Being) [67].
   Contributions and scope: This resource paper describes the
dataset and a standardization framework, with empirical valida-
tion on cross country (XC): each fall meet is the same aerobic race                 Sport                    Women              Men      Women (%)
for a given gender (8k/6k). Track mixes distances and event counts                  Cross Country              29,113       46,376               38.6
per athlete per meet, and road distances/conditions are inconsistent;               Indoor Track                9,965       19,630               33.7
track and road policies are specified but not validated here. We do                 Outdoor Track              11,967       24,631               32.7
not report predictive benchmarks here. Those belong in separate                     Road Race                     986        1,200               45.1
analytical papers. We present:                                                      Total                     52,031        91,837               36.2
                                                                                    Unique athletes           12,364        18,987               39.4
(1) NRCD - 143,868 results (36.2% women) across four sports;                              Table 3: Results by sport and gender
(2) Community-governed curation - results added by community
and approved by domain experts;
(3) Environmentally aware standardization - converted-only
and standardized modes with a derived heat law (𝑘=0.0016) and the       Sport               Gender Sprint            Mid        Dist. Relay Field           Total
‘nrcd’ Python package;                                                  Cross Country F                       0         0    29,113     0     0            29,113
(4) Gender-stratified empirical checks - separate analyses for          Cross Country M                       0         0    46,376     0     0            46,376
men and women.                                                          Indoor Track F                    2,851     1,018     3,453 1,129 1,514             9,965
                                                                        Indoor Track M                    6,184     2,019     7,175 2,003 2,249            19,630
                                                                        Outdoor Track F                   3,853     1,563     3,904 729 1,918              11,967
2    Related Work                                                       Outdoor Track M                   7,808     3,425     8,977 1,534 2,887            24,631
                                                                        Road Race     F                       0         0       986     0     0               986
Open running data: Prior open collegiate work uses less than a          Road Race     M                       0         0     1,200     0     0             1,200
thousand hand-curated results [43]. No prior resource offers close
to 100,000+ results, with course and weather metadata.                  All                 -         20,696 8,025 101,184 5,395 8,568 143,868
   Standardization. Riegel’s law [61], Maurer elevation factors [39],   Table 4: Results by category. Sprint.: ≤400 m and hurdles; mid:
and weather–performance work [17, 78, 64] exist separately; NRCD        401-1000 m; dist.: >1000 m and steeplechase.
integrates them with a quadratic heat surrogate fit to Hadley’s
coaching bands [79], excluding AQI adjustment [17].
   Community sports data: Fitness apps record training, not
officiated meets [23, 40]. NRCD provides governed meet results          historical (2003-July 2023). Of 143,868 results, 65,622 are compre-
with unique ids for user tracking.                                      hensive and 78,246 historical. The same athlete_id links sports;
                                                                        11,601 athletes (37.0%) appear in ≥2 school years and 5,584 (17.8%)
                                                                        in ≥3.
3    The NRCD Dataset
NRCD covers Cross Country, Indoor Track, Outdoor Track, and Road        4     Community-Governed Curation
Race. Tables 1-2 summarize the approved export; Table 2 splits          NRCD is open-contributed: coaches, athletes, and volunteers sub-
comprehensive (meet date ≥ August 2023, richer metadata) from           mit meets; no entry is added until an admin with domain expertise

NRCD: An Open Database of Collegiate Running with Unified Performance Standardization                                           CIKM ’26, November 07–11, 2026, Rome, Italy




                                                             Figure 1: NRCD data and standardization pipeline


approves it against public postings. Admins also review public meet                                Gender-stratified analysis: We recommend fitting, evaluat-
results and registered teams nationwide to add missing meets, so                               ing, and reporting all models separately by gender (Section 6),
coverage is broader than user submissions alone. Approved meets                                never pooling raw or adjusted seconds across men and women.
grew from 78 to 145, 335, and 274 per year (2022-2025). Potential ath-                             Temperature: Heat index 𝐻 is temperature plus dew point
lete merges follow a standard record-linkage procedure [14]: the sys-                          (◦ F) [64]. We fit a batchable quadratic surrogate to Hadley’s coach-
tem suggests pairs that exceed 90% similarity and an admin reviews                             ing bands [79] (not peer-reviewed physiology):
each suggestion. Parallel queues handle potential meet merges and                                                                               𝑝 (𝐻 )
meet-series links across years. Public exports will continue to be                                  𝑝 (𝐻 ) = 𝑘 (𝐻 − 100) 2,    𝑓weather = 1 −          , 𝐻 > 100, (3)
                                                                                                                                                 100
updated yearly. Exports strip PII and include datasheets [76, 21];
                                                                                               with 𝑓weather =1 for 𝐻 ≤100, for aerobic events per Table 5. We fit
weather via OpenWeatherMap is included where course records
                                                                                               𝑘=0.0016 to Hadley midpoints only (Table 6), not finish times.
exist [53].
                                                                                                  AQI: Measured where available but omitted from 𝑓𝑖 since it is
                                                                                               confounded with temperature and dew point [17].
5     Unified Standardization Framework                                                           Elevation and course length: 𝑓elev = 1.04𝑔 ·0.9633𝑙 for gain/loss
Figure 1 summarizes the pipeline: approved results join athletes,                              grades 𝑔, 𝑙 [39] (ft→grade% via measured length). Measured course
teams, events, and course metadata; sport-specific factors (Table 5)                           length differing from reported distance adds (𝑑 actual /𝑑 reported )𝑏 be-
yield comparable times within sport and gender. For XC, factors                                fore converting to 𝑑 target .
apply in fixed order: weather, grade, venue altitude (𝑓alt ), measured-                           Venue altitude: 𝑓alt = 𝑡 sea /𝑡 alt from the gender-stratified Péronnet-
vs.-reported course length, then Riegel conversion to 𝑑 target (Equa-                          Thibault model [56, 55] at 𝑑 actual : MAP reduced at meet elevation;
tion 2; heat in Section 6.1).                                                                  air density from barometric pressure when recorded.
   Raw time 𝑡 raw maps to standardized time via multiplicative fac-                               Converted only vs. standardized: We present converted (dis-
tors and Riegel conversion [61]:                                                               tance and course-length, no weather/elevation) and standardized ad-
                                                                                               justments. Converted-only times can absorb fall-season cooling and
                               𝑑 target 𝑏
                                       
                                                                                               grade, inflating apparent within-season fitness gains (Section 6.3).
                      Ö
    𝑡 std = 𝑡 raw ·       𝑓𝑖 ·            ,    𝑏 ∈ {1.055 (M), 1.08 (F)}.                (1)
                      𝑖
                               𝑑 actual                                                           Track: Equation 1 with NCAA facility-indexing multipliers [48,
                                                                                               47, 3, 15] (tabulated 𝛼; repo lookup). Outdoor sprint/hurdle wind
1 For XC,
                                                                                               uses per-result wind with event-specific calm-equivalent Δ𝑡 [36, 60,
                                                                                               59, 45, 71]: 100 m (Linthorne); 200 m (Quinn Table 2, straight-gauge);
                                                                          𝑑 target 𝑏
                                                                    𝑏           
                                                         𝑑 actual                              110 m hurdles (Spiegel & Mureika); 400 m (Quinn’s curved-track
        𝑡 std = 𝑡 raw · 𝑓weather · 𝑓elev · 𝑓alt ·                      ·             ,   (2)
                                                        𝑑 reported        𝑑 actual             simulation); same 𝑓alt when 𝑧 is set; heat on outdoor mid/distance.
with 𝑑 target ∈ {8000 m, 6000 m} for men and women (NIRCA de-                                     XC and Road: Equation 1 with Riegel, 𝑓weather , 𝑓elev , course-
                                                                                               distance accuracy, and 𝑓alt when metadata exist.
faults) [49]. The same exponent 𝑏 is used twice: (𝑑 actual /𝑑 reported )𝑏
corrects short or long measured courses relative to the listed dis-
                                                                                               6    Formula Validation (XC)
tance, and (𝑑 target /𝑑 actual )𝑏 converts to the gender reference (8 km/6 km).
                                                                                               We validate on XC because athletes typically race one distance
                                                                                               across a season (women 6 km, men 8 km), enabling within-athlete
1We adopt Riegel’s gender-specific fatigue factors [61] (𝑏=1.055 men, 1.08 women),
                                                                                               cross-meet checks. Track mixes events and road race regularity
not a pooled population 𝑏 . Classical Riegel and later predictors often use 𝑏=1.06 [7];
modern record refits vary by discipline (≈1.04–1.12). On NRCD XC, substituting 𝑏=1.06          is inconsistent, so they are not validated here. All summaries are
changes validation percentages by <0.5 pp.                                                     gender-stratified for XC; never pooled together.

CIKM ’26, November 07–11, 2026, Rome, Italy                                                                                                                        Karr et al.


 Factor                            Cross Country In. track Out. track Road                   Group                   𝑛      Raw       Conv.       Std.     Reduct.
 Riegel distance                        ✓                   ✓              ✓       ✓         Women (6 km)       2,201     108.09      54.66     52.86           51.1%
 Heat ( 𝑓weather )                      ✓                   —            mid+      ✓         Men (8 km)         3,984      85.56      59.12     55.27           35.4%
 Wind (per-result)                      —                   —            sprint    —
 Elevation gain/loss                    ✓                   —              —       ✓   Table 8: Median within-athlete cross-meet SD (XC, ≥ 3
 Course distance accuracy               ✓                   —              —       ✓   meets/season). Reduct. = raw vs. standardized.
 AQI*                                   ✓                   —              ✓       ✓
 Altitude                               ✓                   ✓              ✓       ✓
 Track length & banking                 —                   ✓              —       —
 Table 5: Adjustment factors by sport (AQI only measured)                                         Group        𝑛 Conv. only              Full std. Inflat. (%)
                                                                                                  Women 5,653 44.4 [41.7, 47.0] 38.6 [35.5, 41.5] 15 [11, 21]
                                                                                                  Men   9,130 41.0 [39.0, 43.3] 34.2 [32.4, 36.5] 20 [17, 24]
                                                                                       Table 9: Median within-season improvement (sec) with 95%
               𝐻      Hadley (%) Mid (%) Quad. (%) 𝑓weather                            bootstrap CIs. Inflat. (%) = 100 × (medianconv /medianstd − 1).
               110       0.0-0.5       0.25          0.16            0.9984
               120       0.5-1.0       0.75          0.64            0.9936
               145       3.0-4.5       3.75          3.24            0.9676
               160       4.5-6.0       5.25          5.76            0.9424               Converted-only inflates median within-season improvement by
               175      8.0-10.0       9.00          9.00            0.9100            15% (women) and 20% (men) versus full standardization because
  Table 6: Hadley bands vs. quadratic surrogate (𝑘=0.0016).                            fall cooling and grade remain in converted-only times. Gender-
                                                                                       stratified RF/GB (train 2023, test 2024) predict improvement rate
                                                                                       (s/day) from season-level XC features: converted-only times often
                                                                                       meet or exceed standardized test 𝑅 2 (RF men 0.740 vs. 0.728, women
           𝑘         W reduc. (%) M reduc. (%) W infl. (%) M infl. (%)
                                                                                       0.712 vs. 0.715; GB men 0.587 vs. 0.561, women 0.592 vs. 0.516; only
           0.0010            50.9             35.1               9            13
           0.0016            51.1             35.4              15            20       GB women significant). The paired Δ𝑅 2 is an external check the
           0.0020            50.9             35.1              19            24       variance drop alone cannot give; environment in non-standardized
Table 7: XC heat-𝑘 sensitivity. Reduc. = cross-meet SD; inflat.                        times is residual confounding. Without full standardization,
= converted vs. full.                                                                  models risk predicting external factors, not the athlete.
                                                                                          Limitations: Statistics only reflect NIRCA club competition. Pre-
                                                                                       August 2023 entries lack complete metadata. Results are adjusted
                                                                                       for environmentally aware standards, not individual training plans.
6.1       Heat Surrogate                                                               Variance and improvement validation only uses XC.
(1) Band fidelity: 𝑘=0.0016 matches Hadley slowdown ranges in
percent (Table 6), with RMSE 0.34 pp vs. band midpoints and 70% of                     7   Conclusion
𝐻 ∈ [101, 180] inside published ranges (fidelity to the heuristic [64],                NRCD is the first open large-scale collegiate running dataset with
not independent physiological validation). (2) Structure: 𝑓weather =1                  documented standardization. A derived heat surrogate is validated
for 𝐻 ≤100; monotone decrease as 𝐻 rises. (3) Plausibility: on                         against Hadley’s piecewise bands, not finish-time regression. Gender-
57,802 XC rows with weather, mean factor 0.990 when 𝐻 >100.                            stratified XC checks show that full standardization reduces within-
Finish-time recalibration of 𝑘 is unstable and rejected. Validation                    athlete cross-meet variability (51.1% women, 35.4% men vs. raw) and
metrics are stable for 𝑘 ∈ {0.001, 0.0016, 0.002} (Table 7).                           avoids overstating within-season improvement relative to converted-
                                                                                       only times. We recommend gender-stratified modeling on all deriv-
6.2       Within-Athlete Variance                                                      ative work. Finally, we release a Python standardization package
For athletes with ≥ 3 regular-season XC meets per season (nationals                    ‘nrcd’, removing the bulk-export barrier for sports informatics.
excluded), Table 8 reports median cross-meet SD on raw, converted-
only, and standardized times (6 km/8 km). Reductions vs. raw under                     Ethics Statement
standardization (51.1% women, 35.4% men) are mostly mechani-                           All of our data is obtained from the NRCD, which is publicly ac-
cal distance conversion (96.7%/87.3% of the SD drop); converted                        cessible. We remove all PII such as links and persons’ names and
to standardized isolates the environmental stack (3.3%/6.5% fur-                       have research permission to use and publish NRCD’s dataset. The
ther SD reduction). Lower variance is necessary but not sufficient;                    University of Notre Dame IRB classified this work as not human
Section 6.3 tests whether environment removes confounding.                             subjects research (protocol 25-05-9348). Users must not attempt to
                                                                                       re-identify athletes or merge NRCD with external identity sources.
6.3       Within-Season Improvement
For athletes with ≥ 2 regular-season races, improvement is first-                      Acknowledgments
race minus best later finish times on the gender reference distance                    We greatly appreciate Tom Meurer for supporting the initial project
(positive = faster later). Table 9 compares converted only versus                      in Notre Dame’s Advanced Database class. We also thank the mem-
standardization on the same athlete-seasons; brackets give 95%                         bers and staff of NIRCA, the CRC Coaches Poll, the Notre Dame
percentile-bootstrap CIs (2,000 replicates).                                           Running Club, and Notre Dame RecSports for their support.

NRCD: An Open Database of Collegiate Running with Unified Performance Standardization                                                CIKM ’26, November 07–11, 2026, Rome, Italy


Generative AI Usage Disclosure                                                                       on recreational runner’s intrinsic motivation. In International Conference on
                                                                                                     Human-Computer Interaction. Springer, 359–373.
Moderate AI use (Cursor, Claude) was used for code generation                                 [24]   Héctor Gutiérrez, Eduardo Piedrafita, Pablo Jesús Bascuas, Irela Arbonés, César
and paper editing, though all content is validated as our own. No                                    Berzosa, and Ana Vanessa Bataller-Cervero. 2025. Real-time performance pre-
                                                                                                     diction in long-distance trail running: a practical model based on terrain diffi-
AI was used for result upload or validation.                                                         culty and pacing variability. Sports, 13, 11, 385.
                                                                                              [25]   Brian Hanley. 2018. Pacing profiles of senior men and women at the 2017 iaaf
References                                                                                           world cross country championships. Journal of sports sciences, 36, 12, 1402–
                                                                                                     1406.
 [1]   Nash Anderson et al. 2023. Under-representation of women is alive and well in
                                                                                              [26]   Brian Hanley. 2014. Senior men’s pacing profiles at the iaaf world cross country
       sport and exercise medicine: what it looks like and what we can do about it.
                                                                                                     championships. Journal of sports sciences, 32, 11, 1060–1065.
       (2023).
                                                                                              [27]   Florentina J Hettinga, Andrew M Edwards, and Brian Hanley. 2019. The science
 [2]   Athletic.net. 2026. Athletic.net.
                                                                                                     behind competition and winning in athletics: using world-level competition
 [3]   Kyle R Barnes and Rita Malcata. 2017. Conversion index for running on differ-
                                                                                                     data to explore pacing and tactics. Frontiers in Sports and Active Living, 1, 11.
       ent indoor track and field facility types. International Journal of Performance
                                                                                              [28]   Christina R Hollis, Rachel M Koldenhoven, Jacob E Resch, and Jay Hertel. 2021.
       Analysis in Sport, 17, 4, 375–384.
                                                                                                     Running biomechanics as measured by wearable sensors: effects of speed and
 [4]   Ling Beisecker, Patrick Harrison, Marzia Josephson, and JD DeFreese. 2024.
                                                                                                     surface. Sports biomechanics.
       Depression, anxiety and stress among female student-athletes: a systematic
                                                                                              [29]   Wouter Hoogkamer, Shalaya Kipp, Barry A Spiering, and Rodger Kram. 2016.
       review and meta-analysis. British journal of sports medicine, 58, 5, 278–285.
                                                                                                     Altered running economy directly translates to altered distance-running per-
 [5]   Thibault Besson, Robin Macchi, Jeremy Rossi, Cedric YM Morio, Yoko Kuni-
                                                                                                     formance. Medicine & Science in Sports & Exercise, 48, 11, 2175–2180.
       masa, Caroline Nicol, Fabrice Vercruyssen, and Guillaume Y Millet. 2022. Sex
                                                                                              [30]   Kieran Howle, Adam Waterson, and Rob Duffield. 2020. Injury incidence and
       differences in endurance running. Sports medicine, 52, 6, 1235–1257.
                                                                                                     workloads during congested schedules in football. International journal of sports
 [6]   Cheri A Blauwet, Emily M Brook, Adam S Tenforde, Elizabeth Broad, Caroline
                                                                                                     medicine, 41, 02, 75–81.
       H Hu, Eliza Abdu-Glass, and Elizabeth G Matzkin. 2017. Low energy availability,
                                                                                              [31]   Sandra K Hunter et al. 2023. The biological basis of sex differences in athletic
       menstrual dysfunction, and low bone mineral density in individuals with a
                                                                                                     performance: consensus statement for the american college of sports medicine.
       disability: implications for the para athlete population. Sports Medicine, 47, 9,
                                                                                                     Translational Journal of the American College of Sports Medicine, 8, 4, 1–33.
       1697–1708.
                                                                                              [32]   Jessica J James et al. 2023. Underrepresentation of women in exercise science
 [7]   Duncan AJ Blythe and Franz J Király. 2016. Prediction and quantification of
                                                                                                     and physiology research is associated with authorship gender. Journal of Ap-
       individual athletic performance of runners. PLoS One, 11, 6, e0157257.
                                                                                                     plied Physiology, 135, 4, 932–942.
 [8]   Laurent Bosquet, Jonathan Montpetit, Denis Arvisais, and Iñigo Mujika. 2007.
                                                                                              [33]   Dina C Janse van Rensburg et al. 2021. Managing travel fatigue and jet lag in
       Effects of tapering on performance: a meta-analysis. Medicine & Science in
                                                                                                     athletes: a review and consensus statement. Sports Medicine, 51, 10, 2029–2050.
       Sports & Exercise, 39, 8, 1358–1365.
                                                                                              [34]   Jie Kang, Nicholas A Ratamess, Avery D Faigenbaum, Jill A Bush, Caitlyn
 [9]   John R Brotherhood. 2008. Heat stress and strain in exercise and sport. Journal
                                                                                                     Finnerty, Michael DiFiore, Andy Garcia, and Noah Beller. 2023. Time-of-day ef-
       of science and medicine in sport, 11, 1, 6–19.
                                                                                                     fects of exercise on cardiorespiratory responses and endurance performance—a
[10]   Georgie Bruinvels et al. 2021. Prevalence and frequency of menstrual cycle
                                                                                                     systematic review and meta-analysis. The Journal of Strength & Conditioning
       symptoms are associated with availability to train and compete: a study of
                                                                                                     Research, 37, 10, 2080–2090.
       6812 exercising women recruited using the strava exercise app. British Journal
                                                                                              [35]   Thierry M Lejeune, Patrick A Willems, and Norman C Heglund. 1998. Me-
       of Sports Medicine, 55, 8, 438–443.
                                                                                                     chanics and energetics of human locomotion on sand. Journal of Experimental
[11]   Richard J Burden, Katie Morton, Toby Richards, Gregory P Whyte, and Charles
                                                                                                     Biology, 201, 13, 2071–2080.
       R Pedlar. 2015. Is iron treatment beneficial in, iron-deficient but non-anaemic
                                                                                              [36]   Nicholas P Linthorne. 1994. The effect of wind on 100-m sprint times. Journal
       (idna) endurance athletes? a systematic review and meta-analysis. British jour-
                                                                                                     of Applied Biomechanics, 10, 2, 110–131.
       nal of sports medicine, 49, 21, 1389–1397.
                                                                                              [37]   Emily Ann Lundstrom, Nancy I Williams, Heather CM Allaway, Ana Carla
[12]   Robert F Chapman, Jonathon L Stickford, and Benjamin D Levine. 2010. Altitude
                                                                                                     Chierighini Salamunes, and Mary Jane De Souza. 2025. Pre-season energy defi-
       training considerations for the winter sport athlete. Experimental physiology,
                                                                                                     ciency predicts poorer performance during a competitive season in collegiate
       95, 3, 411–421.
                                                                                                     female long-distance runners. European Journal of Sport Science, 25, 3, e12261.
[13]   Tianqi Chen et al. 2015. Xgboost: extreme gradient boosting. R package version
                                                                                              [38]   P Macdermid and Phillippa Grayling. 2021. A comparative analysis of pace,
       0.4-2, 1, 4, 1–4.
                                                                                                     work, and gait during national championship cross-country and road running
[14]   Peter Christen. 2012. The data matching process. In Data matching: concepts and
                                                                                                     events. J Sport Exerc Sci, 5, 4, 230–235.
       techniques for record linkage, entity resolution, and duplicate detection. Springer,
                                                                                              [39]   Julian Maurer. 2018. Race Time Prediction on Individual Historical Training Data
       23–35.
                                                                                                     for Hilly and Non-Hilly Courses. Master’s thesis. Saarland University, German
[15]   Brandon Corts. 2017. Quantitative analysis of 200 meter track times. Ph.D. Dis-
                                                                                                     Research Center for Artificial Intelligence, 66123 Saarbrücken, Germany, (Mar.
       sertation. Massachusetts Institute of Technology.
                                                                                                     2018). Master’s Thesis, Master’s Program of Media Informatics.
[16]   Kerry S Courneya and Albert V Carron. 1991. Effects of travel and length of
                                                                                              [40]   Grant McKenzie and Krzysztof Janowicz. 2017. Ised: constructing a high-
       home stand/road trip on tie home advantage. Journal of Sport and Exercise
                                                                                                     resolution elevation road dataset from massive, low-quality in-situ observations
       Psychology, 13, 1, 42–49.
                                                                                                     derived from geosocial fitness tracking data. PloS one, 12, 10, e0186474.
[17]   Marika Cusick, Sebastian T Rowland, and Nicholas DeFelice. 2023. Impact of
                                                                                              [41]   Kelly Lee McNulty, Kirsty Jayne Elliott-Sale, Eimear Dolan, Paul Alan Swinton,
       air pollution on running performance. Scientific reports, 13, 1, 1832.
                                                                                                     Paul Ansdell, Stuart Goodall, Kevin Thomas, and Kirsty Marie Hicks. 2020.
[18]   Kirsty J Elliott-Sale, Kelly L McNulty, Paul Ansdell, Stuart Goodall, Kirsty M
                                                                                                     The effects of menstrual cycle phase on exercise performance in eumenorrheic
       Hicks, Kevin Thomas, Paul A Swinton, and Eimear Dolan. 2020. The effects of
                                                                                                     women: a systematic review and meta-analysis. Sports medicine, 50, 10, 1813–
       oral contraceptives on exercise performance in women: a systematic review
                                                                                                     1827.
       and meta-analysis. Sports medicine, 50, 10, 1785–1812.
                                                                                              [42]   MileSplit. 2026. MileSplit.
[19]   Peter M Fowler, Wade Knez, Stephen Crowcroft, Amy E Mendham, Joanna
                                                                                              [43]   Matt Millett and TJ Melanson. 2015. Predicting running times from race history.
       Miller, Charli Sargent, Shona Halson, and Rob Duffield. 2017. Greater effect of
                                                                                              [44]   Margo Mountjoy et al. 2018. Ioc consensus statement on relative energy defi-
       east versus west travel on jet lag, sleep, and team sport performance. Medicine
                                                                                                     ciency in sport (red-s): 2018 update. British journal of sports medicine, 52, 11,
       and science in sports and exercise.
                                                                                                     687–697.
[20]   Hugh HK Fullagar, Sabrina Skorski, Rob Duffield, Daniel Hammes, Aaron J
                                                                                              [45]   Jonas R Mureika. 2001. The legality of wind and altitude assisted performances
       Coutts, and Tim Meyer. 2015. Sleep and athletic performance: the effects of
                                                                                                     in the sprints. arXiv preprint physics/0102039.
       sleep loss on exercise performance, and physiological and cognitive responses
                                                                                              [46]   National Collegiate Athletic Association. 2025. Ncaa goals time commitments
       to exercise. Sports medicine, 45, 2, 161–186.
                                                                                                     report. https://ncaaorg.s3.amazonaws.com/research/goals/2026RES_GOALS-
[21]   Timnit Gebru, Jamie Morgenstern, Briana Vecchione, Jennifer Wortman Vaughan,
                                                                                                     TimeCommitmentsReport.pdf. (2025).
       Hanna Wallach, Hal Daumé Iii, and Kate Crawford. 2021. Datasheets for
                                                                                              [47]   National Collegiate Athletic Association. 2012. NCAA indoor track and field
       datasets. Communications of the ACM, 64, 12, 86–92.
                                                                                                     facility indexing conversion summary. https://ncaaorg.s3.amazonaws.com/cha
[22]   Nanci S Guest et al. 2021. International society of sports nutrition position
                                                                                                     mpionships/sports/crosstrack/common/XTF_FacilityIndexingConversionSu
       stand: caffeine and exercise performance. Journal of the international society of
                                                                                                     mmary.pdf. (2012).
       sports nutrition, 18, 1, 1.
                                                                                              [48]   National Collegiate Athletic Association. 2012. NCAA indoor track size con-
[23]   Dorothea Gute, Stephan Schlögl, and Aleksander Groth. 2022. Keep on running!
                                                                                                     version charts. https://ustfccca.org/assets/NCAA-Indoor-Track-Size-Conversi
       an analysis of running tracking application features and their potential impact
                                                                                                     on-Charts.pdf. (2012).
                                                                                              [49]   National Intercollegiate Running Club Association. 2026. NIRCA.

CIKM ’26, November 07–11, 2026, Rome, Italy                                                                                                                             Karr et al.


[50]   Nicole L Nelson and James R Churilla. 2016. A narrative review of exercise-            [76]   Mark D Wilkinson et al. 2016. The fair guiding principles for scientific data
       associated muscle cramps: factors that contribute to neuromuscular fatigue                    management and stewardship. Scientific data, 3, 1, 1–9.
       and management implications. Muscle & nerve, 54, 2, 177–185.                           [77]   Kevin J Wilson and Nina Wilson. 2024. Assessing course difficulty and the
[51]   Rasmus Oestergaard Nielsen, Lotte Rønnow, Sten Rasmussen, and Martin Lind.                    effect of weather in amateur cross country running races. arXiv preprint
       2014. A prospective study on time to recovery in 254 injured novice runners.                  arXiv:2405.09865.
       PloS one, 9, 6, e99877.                                                                [78]   E Zender-Świercz, B Galiszewska, M Telejko, and M Starzomska. 2024. The
[52]   Rasmus Østergaard Nielsen, Erik Thorlund Parner, Ellen Aagaard Nohr, Henrik                   effect of temperature and humidity of air on the concentration of particulate
       Sørensen, Martin Lind, and Sten Rasmussen. 2014. Excessive progression in                     matter-pm2. 5 and pm10. Atmospheric Research, 312, 107733.
       weekly running distance and risk of running-related injuries: an association           [79]   Weichen Zhao. 2015. The effect of weather on track performances: a panel data
       which varies according to type of injury. journal of orthopaedic & sports physical            analysis on carolina godiva track club summer track races.
       therapy, 44, 10, 739–747.
[53]   [n. d.] Openweathermap api. https://openweathermap.org/api. ().
[54]   Richard Michael Page, Adam Field, Ben Langley, Liam David Harper, and Ross
       Julian. 2023. The effects of fixture congestion on injury in professional male
                                                                                              Appendix
       soccer: a systematic review. Sports Medicine, 53, 3, 667–685.
[55]   FRANCOIS Peronnet, G Thibault, and DL Cousineau. 1991. A theoretical anal-
                                                                                              A Supplementary Validation
       ysis of the effect of altitude on running performance. Journal of Applied Physi-
       ology.
                                                                                              A.1 Stepwise variance decomposition (XC)
[56]   François Péronnet and Guy Thibault. 1989. Mathematical analysis of running             For athlete-seasons with ≥ 3 regular-season XC meets (nationals
       performance and world running records. Journal of applied physiology, 67, 1,
       453–465.
                                                                                              excluded), Table 10 reports median cross-meet standard deviation
[57]   Hugh C Pinnington and Brian Dawson. 2001. The energy cost of running on                for four result-time variants: raw; converted-only (Riegel + measured
       grass compared to soft dry beach sand. Journal of science and medicine in sport,       course length); pre-weather env. (grade, altitude, course length on
       4, 4, 416–430.
[58]   Lewis GC Evans Pugh. 1971. The influence of wind resistance in running and             top of converted); and fully standardized (+ heat). Raw→full is
       walking and the mechanical efficiency of work against horizontal or vertical           percent SD reduction from raw to the final column.
       forces. The Journal of physiology, 213, 2, 255–276.                                       What drives the gender gap? Most reduction occurs at the
[59]   Mike Quinn. 2004. The effects of wind and altitude in the 400-m sprint. Journal
       of sports sciences, 22, 11-12, 1073–1081.                                              distance-conversion step (women: raw 108 s to converted 55 s). Of
[60]   Mike D Quinn. 2003. The effects of wind and altitude in the 200-m sprint.              the raw→full median-SD drop, distance conversion accounts for
       Journal of applied biomechanics, 19, 1, 49–59.
[61]   Peter S Riegel. 1981. Athletic records and human endurance: a time-vs.-distance
                                                                                              96.7% (women) and 87.3% (men); the environmental stack (grade,
       equation describing world-record performances may be used to compare the               altitude, heat) accounts for the remaining 3.3% and 12.7%. Equiva-
       relative endurance capabilities of various groups of people. American Scientist,       lent headline numbers isolating environment: converted-only →
       69, 3, 285–290.
[62]   Steven J Rigatti. 2017. Random forest. Journal of insurance medicine, 47, 1,           full standardization further reduces median cross-meet SD by 3.3%
       31–39.                                                                                 (women) and 6.5% (men). Pre-weather columns (grade + altitude
[63]   Jeffrey A Rothschild, Tom Stewart, Andrew E Kilding, and Daniel J Plews. 2024.         + length, no heat) move medians only ∼0.1 to 0.4 s; heat adds an-
       Predicting daily recovery during long-term endurance training using machine
       learning analysis. European Journal of Applied Physiology, 124, 11, 3279–3290.         other ∼1.7 to 3.4 s. Women’s larger raw→full percent (51.1% vs.
[64]   Maximum Performance Running. 2013. Temperature and dew point. https://m                35.4%) therefore reflects a wider pre-adjustment distribution on
       aximumperformancerunning.blogspot.com/2013/07/temperature-dew-point
       .html. (2013).
                                                                                              heterogeneous course distances, not larger heat-index swings. Dis-
[65]   Martin P Schwellnus, Nichola Drew, and Malcolm Collins. 2011. Increased                tance conversion should dominate SD when listed distances vary;
       running speed and previous cramps rather than dehydration or serum sodium              lower raw→full variance is necessary but not sufficient for the
       changes predict exercise-associated muscle cramping: a prospective cohort
       study in 210 ironman triathletes. British journal of sports medicine, 45, 8, 650–      environmental stack. That stack is independently visible as 15% /
       656.                                                                                   20% within-season improvement inflation (main text Table 9) and
[66]   MP Schwellnus. 2009. Cause of exercise associated muscle cramps (eamc)—altered         paired Δ𝑅 2 (Table 13).
       neuromuscular control, dehydration or electrolyte depletion? British journal of
       sports medicine, 43, 6, 401–408.
[67]   [n. d.] Sdg resource document — targets overview. https://sdgs.un.org/sites/def
       ault/files/2020-09/SDG%20Resource%20Document_Targets%20Overview.pdf.                   A.2     Environmental factor distributions
       ().
[68]   Stephen Seiler. 2010. What is best practice for training intensity and duration
                                                                                                      (comprehensive XC)
       distribution in endurance athletes? International journal of sports physiology         Table 12 summarizes adjustment factors on comprehensive-era
       and performance, 5, 3, 276–291.
[69]   Lisa M Sinclair and Pamela Sue Hinton. 2005. Prevalence of iron deficiency             XC results (𝑛=20,190 after nationals exclusion). Medians near 1.0
       with and without anemia in recreationally active men and women. Journal of             confirm that population-level corrections are small on average; tails
       the American Dietetic Association, 105, 6, 975–978.                                    matter for individual meets.
[70]   Ella S Smith, Alannah KA McKay, Megan Kuikman, Kathryn E Ackerman,
       Rachel Harris, Kirsty J Elliott-Sale, Trent Stellingwerff, and Louise M Burke.            Elevation check. After converting stored gain/loss from feet to
       2022. Auditing the representation of female versus male athletes in sports sci-        grade percent before Maurer factors, the elevation median is exactly
       ence and sports medicine research: evidence-based performance supplements.
       Nutrients, 14, 5, 953.
                                                                                              1.0 with P95 1.002, consistent with the corrected unit convention.
[71]   J Spiegel and JR Mureika. 2003. A model of wind and altitude effects on 110-m          Weather drives the only material tail mass among active factors at
       hurdles. Sportscience, 7, 1–12.                                                        the median athlete-season.
[72]   D Travis Thomas, Kelly Anne Erdman, Louise M Burke, et al. 2016. Nutrition
       and athletic performance. Med Sci Sports Exerc, 48, 3, 543–568.
[73]   Track & Field Results Reporting System. 2026. TFRRS: Track & Field Results
       Reporting System.                                                                      A.3      Within-season improvement direction
[74]   Ross Tucker and Timothy D Noakes. 2009. The physiological regulation of pac-
       ing strategy during exercise: a critical review. British journal of sports medicine,
                                                                                              Converted-only result times overstate not only magnitude of within-
       43, 6, e1–e1.                                                                          season improvement (15% / 20% median inflation for women / men)
[75]   Alexandra S Voloshina and Daniel P Ferris. 2015. Biomechanics and energetics           but also the share of athlete-seasons classified as improving (first
       of running on uneven terrain. The journal of experimental biology, 218, 5, 711–
       719.                                                                                   race slower than later best): 69.8% / 68.1% under converted-only
                                                                                              vs. 67.6% / 66.2% under full standardization (∼1.9 to 2.2 pp gap).

NRCD: An Open Database of Collegiate Running with Unified Performance Standardization                                      CIKM ’26, November 07–11, 2026, Rome, Italy


 Group                    𝑛      Raw Conv. Pre-wx Full Raw→full                           Riegel config               Men raw→std Women raw→std Max |Δ| pp

 Women (6 km) 2,201 108.1                       54.7        54.6 52.9            51.1%    Gender-specific (default)           35.4%               51.1%           0.0
 Men (8 km)   3,984 85.6                        59.1        58.7 55.3            35.4%    Unified 𝑏=1.06                      35.8%               50.9%           0.4
                                                                                          Unified 𝑏=1.055                     35.4%               50.8%           0.3
Table 10: Median within-athlete cross-meet SD (seconds) by                                Unified 𝑏=1.08                      36.4%               51.1%           1.0
adjustment stage.                                                                         Table 14: Median within-athlete SD reduction under alternate
                                                                                          Riegel exponents (≥ 3 meets/season).


Group         Dist. share Env. share Conv→full Infl. (%)
                                                                                                Min races    Men 𝑛      Men infl.     Women 𝑛    Women infl.
Women                  96.7%                   3.3%                 3.3%            15
                                                                                                2             9,130        19.9%         5,653            15.0%
Men                    87.3%                  12.7%                 6.5%            20          3             4,055        18.9%         2,233             7.5%
Table 11: Attribution of XC raw→full median-SD drop                                             4             1,340        16.8%           739            13.5%
(Dist./Env. shares) vs. converted→full SD reduction and im-                               Table 15: Converted-only median improvement inflation vs.
provement inflation.                                                                      full standardization by minimum races per athlete-season.



  Factor subset           Median Mean                 P05 to P95 % outside [0.95, 1.05]
  Weather (all rows)          0.993     0.990    0.967 to 1.000                     0.5      Why RF ≈ GB? Direction is usually converted ≥ standardized
  Weather (𝐻 >100 only)       0.990     0.988    0.966 to 1.000                     0.6   (RF women is essentially tied within bootstrap noise). RF gaps
  Elevation (grade)           1.000     1.000    1.000 to 1.002                     0.0   are small and not significant at 95%; GB gaps are larger, with
  Altitude (Péronnet)         0.996     0.996    0.993 to 1.000                     0.0
                                                                                          women’s GB Δ𝑅 2 significant (CI excludes 0). This suggests that
Table 12: Factor 𝑓 such that adjusted time = 𝑓 × prior result                             a flexible but regularized fit still exploits environmental structure
time (comprehensive XC).                                                                  left in converted-only labels more than RF does. Neither model uses
                                                                                          weather columns directly; environment enters only through result
                                                                                          times.
                  Model Gender    Conv.         Std. Δ𝑅 2 95% CI
                  RF    Men           0.740   0.728     [ −0.006, +0.037]
                                                                                          A.5       Extended robustness checks
                  RF    Women         0.712   0.715     [ −0.034, +0.034]                 A.5.1 Riegel exponent sensitivity. Gender-specific exponents (𝑏=1.055
                  GB    Men           0.587   0.561     [ −0.006, +0.059]
                  GB    Women         0.592   0.516     [+0.033, +0.125]
                                                                                          men, 𝑏=1.08 women) are the default design choice from Riegel’s ta-
                                                                                          ble, not a post-hoc fit. A unified 𝑏=1.06 (classical single-exponent
Table 13: Test 𝑅 2 by result-time adjustment. Δ𝑅 2 = 𝑅conv
                                                      2       2 ;
                                                           − 𝑅std
                                                                                          simplification [7]) shifts XC variance-validation percentages by at
95% CI excludes 0 only for GB women.
                                                                                          most 0.4 pp (Table 14). The larger 1.0 pp shift appears only un-
                                                                                          der the stress test that substitutes 𝑏=1.08 for both genders (men’s
                                                                                          reduction 35.4%→36.4%), which is not our deployed configuration.

Directional bias is modest but aligned with inflation: environmental                      A.5.2 Finisher-only export and minimum-race sensitivity. The pub-
drift in unadjusted result times mimics fitness gains.                                    lic export contains approved finisher times only; DNS/DNF are
                                                                                          absent as rows. XC improvement inflation is stable when requiring
A.4      Illustrative ML 𝑅 2 and bootstrap uncertainty                                    ≥ 2, ≥ 3, or ≥ 4 races per athlete-season (men 16.8 to 19.9%, women
The illustrative analysis is a demonstration, not a benchmark: gender-                    7.5 to 15.0%; Table 15). Only 18.6% of XC athlete-seasons have ≥ 3
stratified models predict within-season improvement rate (s/day)                          races, so sparse-season athletes dominate the ≥ 2 race demo.
from season-level features derived from the same result times (train                      A.5.3 Outdoor track wind and venue factors. Comprehensive out-
2023, test 2024; ≥ 2 XC meets). Table 13 reports random forest and                        door track (𝑛=20,028 parseable results): sprint/hurdle events (≤
gradient boosting; 95% CIs are percentile bootstrap on the test set                       400 m) with wind logic applicable on 7,429 rows, but wind recorded
(2,000 replicates).                                                                       on only 7.0% of those. Among applicable rows the wind-factor me-
   Why report 𝑅 2 at all? Features include within-season time                             dian is 1.0 (P95 1.055). NCAA venue length/banking factors are
summaries (first_time, best_time, slope, etc.) built from the result                      unity at the median for this corpus (lap metadata sparse). The full
times under test, so high 𝑅 2 is expected and is not external predictive                  track pipeline (wind when present, heat, altitude) yields median fac-
validity. The relevant comparison is paired: same features, same                          tor 0.999 with 9.8% of rows outside [0.98, 1.02]; meet-level weather
splits, two result-time variants. Converted-only times embed fall                         coverage remains 4.6%.
cooling and course grade; standardized times partial those out.
Higher 𝑅 2 under converted-only therefore signals that the model                          A.5.4 Cross-sport standardization magnitude. Table 16 summarizes
can exploit environmental structure left in the label (confounding,                       comprehensive-era adjustment factors (adjusted/raw) for running
not added athlete signal).                                                                events. XC shows the largest tail mass (52.4% outside [0.98, 1.02])

CIKM ’26, November 07–11, 2026, Rome, Italy                                                                                                       Karr et al.


    Sport                   𝑛     Median factor   % outside [0.98, 1.02]                    Gender     𝑅 2 conv.    𝑅 2 std.         Δ𝑅 2
    Cross Country      31,450             0.985                     52.4                    Men           0.720      0.720        0.000
    Outdoor Track      18,619             0.998                      9.7                    Women         0.771      0.727       +0.044
    Indoor Track       14,693             1.000                      0.1   Table 18: Meet-redacted temporal split (train 2023; test 2024
    Road Race             854             0.995                      2.3
                                                                           with 25% of meets removed from feature construction).
Table 16: Comprehensive-era running results: full sport-
appropriate adjustment pipeline.

                                                                           Gender            𝑛    P1     P5   P10    P25       P50   P75    P90   P95   P99
                                                                           Men (8 km)   13,962 25:03 26:09 26:49 28:16 30:20 33:02 36:16 38:54 47:02
                                                                           Women (6 km) 9,603 21:53 23:07 23:52 25:21 27:19 29:43 32:32 34:30 40:13
             Gender     𝑛 both     Spearman 𝑟     Med. XC best
                                                                           Table 19: Career PR for all athletes with ≥ 1 parseable XC
             Women          598           0.538           26:13            result (mm:ss); nationals included.
             Men            688           0.431           29:05
Table 17: Athletes with ≥ 1 XC and ≥ 1 road result: Spearman
correlation of career-best standardized times (XC median
shown; road distances are heterogeneous so road medians                    B    Cross Country Performance Band and NCAA
are not comparable).                                                            Context
                                                                           NIRCA club competition spans NCAA Division I-caliber athletes to
                                                                           recreational 5K-equivalent efforts. To contextualize ability spread,
                                                                           we report each athlete’s career personal record (PR): the fastest fully
                                                                           standardized XC result time across all school years and meets
because distance conversion and course metadata move times ma-             in the export, including the NIRCA nationals championship
terially. Indoor track is tight at the median (0.09% outside band);        (8 km men, 6 km women). Tables 22–23 use these standardized PRs,
outdoor track and road sit between.                                        not raw meet race times. Nationals are excluded from formula-
                                                                           validation summaries in the main text because they are a single
A.5.5 Road race exploratory transfer checks. Road racing shares            end-of-season championship, but they belong in PR tables because
XC’s Riegel + weather + elevation stack (main-text Table 5) but            many athletes peak there. One row per athlete, not per result or per
does not collapse every finish to a single gender target distance:         season. Table 19 summarizes the full export; Table 20 restricts to
a 5 km and a half marathon remain different events after length            longitudinal subsets used in season-trajectory and improvement
correction. Within-athlete SD on mixed road distances is there-            work (≥ 2 or ≥ 3 distinct school years with XC results; optional ≥ 2
fore dominated by event choice, not environment, and XC-style              races in each qualifying year to mirror the main-text improvement
variance reduction is the wrong primary metric. We instead report          demo, which still excludes nationals from within-season slopes).
(i) comprehensive-era factor magnitudes and (ii) rank correlation          Multi-season athletes are faster at every percentile (retention bias:
between each athlete’s best fully standardized XC time and best            committed runners return; one-meet newcomers drop out).
standardized road time as a transfer check that the shared stack              Anchor definition. Collegiate comparison times are team scor-
preserves athlete ordering across surfaces.                                ing depth, not individual place at nationals or whole-roster medians.
    On comprehensive road rows (𝑛=865), median weather and ele-            XC teams score their top five finishers; sixth and seventh runners
vation factors are near 1.0 (weather mean 0.994; 3.6% of weather           displace opponents but do not add points. We therefore anchor on
factors outside [0.98, 1.02]). Among athletes with ≥ 2 road fin-           the 5th runner among the top-15 teams at each division’s national
ishes, environmental adjustment trims median within-athlete SD             championship—the slowest counting scorer on a top-tier team. This
by only 0.2–1.5%—consistent with sparse grade/weather metadata             requires only five finishers per team (nearly all championship teams
and heterogeneous race distances, not a failed pipeline. Moderate          field at least five; only ∼95% field seven). NIRCA anchors are fit
XC↔road Spearman correlations (Table 17) support transfer of               from standardized NRCD nationals results (2015+); NCAA, NAIA,
the shared stack without claiming XC-grade validation for road.            and NJCAA anchors are approximate from published championship
Indoor/outdoor track remain formula-shipped with NCAA/wind                 team results. Anchors are illustrative, not formal equivalence tests.
literature factors pending denser metadata and event-homogeneous              NIRCA vs. collegiate team depth. Table 21 orders benchmarks;
validation designs.                                                        Table 22 counts exceedance; Table 23 lists the between-anchor bands
                                                                           that explain where NIRCA club runners sit relative to varsity na-
A.5.6 Meet-redacted temporal ML split. The illustrative ML demo            tionals depth. For men, NIRCA (∼26:30) sits between D1 (∼26:00)
uses train 2023 / test 2024. To stress meet-level leakage, we rebuild      and D2 (∼28:00); 3.3% of athletes are in the NIRCA–D1 gap. For
2024 test features after randomly withholding 25% of 2024 meets            women, NIRCA (∼23:30) sits between D1 (∼22:00) and D2 (∼24:00):
(25 meets) from each athlete’s race history; labels are unchanged.         only 1.3% of career PRs reach D1 5th-runner pace vs. 7.3% at NIRCA
Random-forest 𝑅 2 shifts slightly but the conv. vs. std. gap remains       and 11.0% at D2.
modest (men Δ𝑅 2 =0.000; women +0.044; Table 18), comparable in               Interpretation. About 25% of career PRs occur at NIRCA nation-
magnitude to the temporal bootstrap CIs in Table 13.                       als meets, so excluding them materially understated the elite tail.

NRCD: An Open Database of Collegiate Running with Unified Performance Standardization                               CIKM ’26, November 07–11, 2026, Rome, Italy



Cohort                        Gender              𝑛         P5     P50      P95         Sport       Era               Weather (%) Course feat. (%)
                                                                                                                       Res. Meet Res.       Meet
All athletes                  Men   13,962 26:09 30:20 38:54
All athletes                  Women 9,603 23:07 27:19 34:30                             XC         comprehensive 99.9 99.3 38.5                         18.2
                                                                                        XC         historical     27.2 14.3 3.0                          0.8
 ≥ 2 school years             Men             5,336 25:35 28:54 34:54                   Out. track comprehensive 35.0    4.6 —                            —
 ≥ 2 school years             Women           3,321 22:30 25:54 31:16                   Road       comprehensive 100.0 100.0 33.4                       43.2
 ≥ 3 school years             Men             2,596 25:19 28:16 33:27               Table 24: Metadata coverage: share of results vs. share of
 ≥ 3 school years             Women           1,479 22:10 25:15 30:04               meets (altitude omitted; >97% throughout).

 ≥ 2 yr, ≥ 2 races/yr Men   3,224 25:22 28:24 33:40
 ≥ 2 yr, ≥ 2 races/yr Women 1,930 22:11 25:22 30:04
                                                                                    with multi-year club runners; P99 (men 47:02, women 40:13) re-
Table 20: Career PR by longitudinal cohort (Aug 1 school-
                                                                                    flects that long tail. Longitudinal cohorts (Table 20) are the relevant
year boundary; Section D). Anchor exceedance by cohort is
                                                                                    ability reference for papers that filter to ≥ 2 school years (36.7%
in Table 22.
                                                                                    of XC athletes in Section D) or require ≥ 2 regular-season races
                                                                                    per season before estimating improvement: median PR shifts ∼1:20
                                                                                    to 1:30 faster, and the share at NIRCA 5th-runner pace roughly
        Benchmark                                Men (8k) Women (6k)                doubles (e.g. men 7.5% to 14–20%; women 7.3% to 14–20%). Even
        NCAA D1 All-American                       ∼24:00          ∼20:00           in those subsets, NCAA D1 5th-runner pace remains uncommon
        NCAA D1 5th runner (top-15 teams)          ∼26:00          ∼22:00           (≤12% men, ≤4% women).
        NIRCA nationals 5th runner (NRCD fit)      ∼26:30          ∼23:30
        NCAA D2 5th runner                         ∼28:00          ∼24:00
        NAIA 5th runner                            ∼28:30          ∼24:30           C      Metadata Missingness: Results vs. Meets
        NCAA D3 5th runner                         ∼29:30          ∼25:30
        NJCAA 5th runner                           ∼28:30          ∼25:30
                                                                                    Result-level coverage counts every row with a join to course meta-
                                                                                    data; meet-level coverage counts a meet if any result in that meet
Table 21: Standardized anchor times (fastest→slowest). “5th
                                                                                    has the field. Meet-level rates are lower when large invitationals
runner” = fifth counting finisher on each of the top-15 teams
                                                                                    contribute many results from a single weather-enriched row, and
at that division’s nationals (Section B).
                                                                                    are often the more honest unit for season-trajectory analysis (one
                                                                                    environment per competition day).
                                                                                       Big-meet skew. Among comprehensive-era XC meets (𝑛=280),
                 Anchor§                        Men Women
                                                                                    the largest 10 meets contain 28.0% of all results; the largest 25 con-
                                                                                    tain 45.5%. Median meet size is 25 results (max 1,361). Result-level
                 NCAA D1 All-American            0.1%    0.0%
                 NCAA D1 5th runner              4.2%    1.3%                       weather coverage therefore overstates how uniformly metadata
                 NCAA D2 5th runner             21.6%   11.0%                       blanket the calendar.
                 NCAA D3 5th runner             40.2%   26.9%
                 NAIA 5th runner                27.7%   15.4%
                                                                                       Future releases. Planned extensions include backfilling course
                 NJCAA 5th runner               27.7%   26.9%                       gain/loss and measured length for high-volume invitationals, ex-
                 NIRCA nationals 5th runner      7.5%       7.3%                    panding outdoor-track weather joins, and documenting per-meet
                                                                                    completeness in the datasheet. Historical rows (pre-August 2023)
Table 22: Share of athletes whose standardized career PR is
                                                                                    will remain sparse by design.
at or faster than each anchor (Table 21). § Threshold labels
shortened; times in companion table.
                                                                                    C.1         Geolocation, altitude, and weather
                                                                                                provenance
                                                                                    Comprehensive-era metadata is attached to meets and courses, not
Band (faster anchor → slower)     Men Women Interpretation                          to individual athletes or GPS tracks. Enrichment looks up the meet
D1 5th → NIRCA 5th                3.3%     6.0% NIRCA depth, not D1                 city and state through OpenWeather Geocoding and uses the first
NIRCA 5th → D2 5th               14.1%     3.7% D2 depth, not NIRCA                 US match. One point represents the whole meet or course row, not
NIRCA 5th → D3 5th               32.7%    19.6% D3 depth, not NIRCA                 points along the race route.
NIRCA 5th → NAIA 5th             20.2%     8.1% NAIA depth, not NIRCA                  Venue altitude on the meet and course records is in feet from
NIRCA 5th → NJCAA 5th            20.2%    19.6% NJCAA depth, not NIRCA
                                                                                    USGS EPQS at those coordinates. It reflects the geocoded host
Table 23: Athletes between adjacent anchors (standardized                           location (often near city center), not elevation sampled along the
career PR). Read row as: faster than the slower anchor but                          course. A rural park can be several miles from that point.
slower than the faster one.                                                            Weather comes from OpenWeather One Call 3.0 timemachine at
                                                                                    the same coordinates. The listed race date and start time are con-
                                                                                    verted to local time (via TimeZoneDB, or the meet timezone when
                                                                                    stored). OpenWeather returns one hourly snapshot, not a minute-
The full export (Table 19) still mixes one-meet recreational starters               level reading. For example, a 10:55 am start uses the 10:00 am hour

CIKM ’26, November 07–11, 2026, Rome, Italy                                                                                              Karr et al.


block. Conditions at the API point may differ from a wooded or            Sport           Athletes ≥ 2 yr P50 meets P90 meets P50 res. P90 res.
exposed part of the course. Air-quality history is only available for     Cross Country    23,565   36.7%         2         4        2           4
meets on or after 27 November 2020. Indoor track is not weather-          Outdoor Track     9,976   30.8%         1         3        2           5
enriched. See Table 24 for coverage rates and Section H.16 for other      Indoor Track      9,657   33.4%         1         2        1           4
race-context factors standardization does not capture.                    Road Race         1,630   20.4%         1         1        1           1
                                                                          All sports       31,351 37.0%         n/a       n/a      n/a         n/a
C.2     Potential athlete, meet, and series merges                        Table 25: Per sport: athletes with results, % with ≥2 school
Duplicate athlete profiles arise when the same runner is entered          years, and within-season meets/results per athlete-season
under slightly different spellings across meets (e.g., “Jonathan” vs.     (medians and P90). All-sports row from full export.
“Jon”, truncated forms, middle initials present/absent). The live
site does not auto-merge. Admin queues follow a standard record-
linkage pipeline [14]: preprocess, block, compare, then classify ac-
cept/reject. Rejecting a pair hides it from future suggestions. False
merges are treated as higher cost than residual duplicates, so border-    already linked in the same series, so an outsider is suppressed
line cases are typically left unmerged. The public export therefore       against the whole series (not just the one year that showed up).
may still contain a small number of split identities; researchers
studying career trajectories should treat multi-id athletes as a resid-   C.3     Historical migration (2003–July 2023)
ual linkage error rather than assuming perfect entity resolution.
                                                                       Roughly half of export rows predate the comprehensive metadata
C.2.1   Potential athlete merges.                                      era. Historical meets were ingested from earlier NRCD/NIRCA dig-
                                                                       ital archives and volunteer-transcribed public results, then passed
   (1) Preprocess names (case/punctuation folded; nickname and
                                                                       through the same admin-approval gate as contemporary submis-
       initial forms retained for comparison).
                                                                       sions. Course weather and measured-distance fields were rarely
   (2) Block on same team + exact last name + first initial (e.g.,
                                                                       available at ingestion time, so those joins remain sparse by design
       John Smith and Johnny Smith).
                                                                       (Table 2 in the main text; Table 24 here). We do not back-impute
   (3) Compare given names with nickname canonization, trun-
                                                                       historical weather from modern APIs unless a meet city, date, and
       cated/initial prefix agreement (e.g., A↔Antonio, Al↔Alexander),
                                                                       start time are trusted; silent backfill would invent precision the
       or Jaro–Winkler ≥ 0.90.
                                                                       archive never had. Users should stratify analyses by era or restrict
   (4) Classify accept/reject in the admin UI.
                                                                       environmental models to comprehensive-era rows.
   Same-gender prefix matches offer one Keep longer name action.
Other same-gender matches offer Choose 1 / Choose 2. Opposite-         C.4 Community submission error rates and
gender pairs, ambiguous blocks (3+ athletes sharing the same last
name + first initial on a team), and pairs whose result date ranges
                                                                               selection
do not overlap and are more than a year apart are listed for review    Every released row is admin-approved against public postings,
but have no quick approve—admins use Open merge only if cer-           which bounds gross fabrication but does not eliminate transcription
tain. Crowded blocks also drop weak prefix-only pairs and require      typos (swapped digits, wrong event assignment). We do not claim a
stronger Jaro–Winkler (≥ 0.97).                                        measured residual error rate: no second independent census of all
                                                                       NIRCA finishes exists against which to compute precision/recall.
C.2.2 Potential meet merges. Suggestions require the same sport,       Selection into NRCD is non-random: active clubs and volunteers
similar meet name (exact normalized match or Jaro–Winkler ≥ 0.90),     contribute more meets; inactive programs and small invitationals
and start/end dates within 31 days of each other. Rejecting a pair     are under-represented. Admin outreach partially offsets this (nation-
hides it from future suggestions. Meet merges combine result rows      wide meet addition), but coverage remains NIRCA-centric rather
under one meet identity.                                               than a census of all U.S. collegiate club running. Historical rows
                                                                       inherit whatever meets were archived, amplifying early-adopter
C.2.3 Potential meet series. Meet series link the same invite across
                                                                       bias. Downstream papers should report era filters and avoid treating
years so Pros can toggle editions and view series records. This
                                                                       missing clubs as structural zeros.
does not combine results (unlike meet merges). Suggestions need
the same sport, matching names (exact full name, or Jaro–Winkler
≥ 0.90 [14] on the distinctive core after stripping shared suffixes    D Longitudinal Depth by Sport
such as “Invitational” / “Regional”), and different calendar years.    Longitudinal modeling requires repeated athlete-seasons. Table 25
Fuzzy groups require every pair to meet the threshold (no transitive   summarizes school-year spans (August 1 boundary) and within-
chaining) and at most one edition per year. Regionals for different    season meet/result counts.
regions (e.g., Northeast vs. Great Lakes) never match. Nationals          Interpretation. XC offers the densest repeated-meet structure
meets are excluded here—they already get year toggles and series       (median 2 meets/season, P90 4) and the highest multi-year retention
records automatically from the nationals flag (same sport). Meets on   among sports (36.7% of XC athletes with ≥2 school years; 17.3% with
the potential meet-merge list (or already queued to merge) are also    ≥3). Track athletes accumulate more results per season (multiple
excluded so near-duplicates are resolved as merges first. Dismiss      events per meet) but fewer meets. Road racing is sparse (median
rejects every pair among the listed editions and any other editions    one result per athlete-season).

NRCD: An Open Database of Collegiate Running with Unified Performance Standardization                              CIKM ’26, November 07–11, 2026, Rome, Italy


E    Public Export Structure and Zenodo Release                                     admin with repository and site credentials can continue approvals
The analysis in this paper uses the approved public CSV export                      for years to come. Open issues/PRs remain the contribution channel
(v2.1.0, August 2026). Zenodo (https://zenodo.org/records/22077479)                 for formulas.
is permanently linked to the GitHub source repository https://gi                       Expected users: (i) Sports-informatics and data-mining researchers
thub.com/National-Running-Club-Database/national_running_                           needing longitudinal, gender-balanced officiated results; (ii) en-
club_database_public_dataset; each Zenodo release is a snapshot                     vironmental and fairness analysts studying weather/grade con-
of that repo. The live submission site (https://nationalrunnin                      founders; (iii) coaches and student clubs standardizing private times
gclubdatabase.com) accepts new meets continuously. Tables 26                        via nrcd; (iv) equity researchers examining women’s club participa-
to 28 summarize tables, joins, and key fields as documented in                      tion (39.4% of athletes). The resource is deliberately not a recruiting
DATASHEET.md and README.md on GitHub [21]; full CSV schemas                         ranking product.
are in README.md, not repeated here.
   Release filtering: Direct identifiers (legal names, profile URLs,
contact fields) are removed before Zenodo upload. Athletes re-                      G    Empowering Users with the nrcd Python
ceive stable pseudonymous athlete_id values; teams retain insti-
                                                                                         Package
tution names because they are already public on meet results pages.
DNS/DNF rows are absent; the export is finisher-only.                               Standardization formulas in the main text are implemented in the
   Re-identification risk and out-of-corpus linkage: Meet times,                    standalone nrcd package (PyPI: https://pypi.org/project/nrcd/;
team, and approximate date are often already public on host-university              source: https://github.com/National-Running-Club-Database
results sites, Milesplit, TFRRS, and NIRCA meet pages linked from                   /nrcd), decoupled from the Zenodo CSVs. Athletes, coaches, and
the project website. NRCD therefore does not introduce a wholly                     researchers can apply the same adjustments to private or newly col-
new class of sensitive facts for most rows; it aggregates and stan-                 lected results. API details are in PARAMETERS_DOC and the package
dardizes information that motivated runners and coaches can al-                     README.
ready look up. Residual risk remains: a motivated party could join                     Use case 1: fair cross-meet XC comparison. A woman runs
athlete_id across meets within NRCD, or link a small number of                      24:10 on a listed 6K course that actually measures 6.2 km, with
distinctive performances back to public web results (out-of-corpus                  ∼120 m of climb at 78 °F; standardize_xc converts distance, grade,
re-identification). We treat this as a misuse scenario rather than a                heat, and altitude to a comparable 6 km finish time. Distances accept
product goal: researchers should not attempt to recover identities,                 km, mi, or meters; weather defaults to °F or temp_unit="C"; grade
publish deanonymized subsets, or merge NRCD with social-media                       accepts vertical m, feet, or percent:
graphs. IRB review classified the public export as non-human-                          Use case 2: outdoor wind vs. indoor banked track.
subjects research with PII removed (University of Notre Dame                        standardize_outdoor_track applies wind_mps on outdoor sprints
protocol 25-05-9348); downstream work should cite the Zenodo                        only; standardize_indoor_track uses lap_length_m and banked
DOI and respect the datasheet use constraints (DATASHEET.md in                      indoors with no wind term.
the GitHub dataset repository).                                                        Use case 3: reproducible research on Zenodo. Load approved
   Recommended acquisition path: Download the Zenodo archive                        CSVs with the package dataset helpers and regenerate paper statis-
(https://zenodo.org/records/22077479) or clone / create a submod-                   tics from the same formulas and StandardizeConfig coefficients
ule of the GitHub dataset repository (https://github.com/National-                  used in Appendix A.5.1.
Running-Club-Database/national_running_club_database_publ                              Use case 4: metadata backfill for new meets.
ic_dataset). Read DATASHEET.md and README.md there for column                       enrich_race_context can populate temperature, dew point, and
semantics, era splits, and intended uses.                                           U.S. venue altitude from city, state, and race datetime; standardiza-
                                                                                    tion itself requires no API keys.
                                                                                       The package is MIT-licensed open source on GitHub: open an
F    Sustainability, Versioning, and Intended Users                                 issue when something is missing or incorrect, or fork and submit
Version control. Public dataset releases are Git-tagged in the                      pull requests with improvements. Cite the resource paper when
dataset repository and mirrored as Zenodo versioned deposits under                  publishing work that relies on its formulas.
a concept DOI so citations resolve to a specific snapshot. Analy-
sis code for this paper lives in a separate GitHub repository with
tagged releases matching the export used here (v2.1.0). The nrcd
package is versioned on PyPI/GitHub independently so formula
                                                                    H Factors Not Covered by NRCD
bug fixes can ship without re-exporting CSVs.                              Standardization
    Update cadence: The live site accepts meets continuously; pub-  Researchers designing studies with NRCD should treat the factors
lic CSV exports are planned yearly (or on major schema changes),    below as potential covariates, stratification variables, or sensitivity
each with an updated datasheet. Meet volume growth (78→145→335→274analyses. They are not defects in the export, but are latent modifiers
approved meets in 2022–2025) is the operational sustainability sig- that standardized times do not encode. NRCD adjusts officiated
nal.                                                                meet times for distance, course length, grade, heat, altitude, and
    Succession: Day-to-day curation is organized around the Na-     (track) venue and wind where metadata exist; the subsections below
tional Running Club Database LLC rather than a single student       cite literature on what remains unmodeled so downstream work
author. Admin approval remains a human gate. Any domain-expert      can bound or explicitly model it [61, 39].

CIKM ’26, November 07–11, 2026, Rome, Italy                                                                                                      Karr et al.


 Table                                  Primary key                             Role
 result.csv                   result_id                                         Finisher time, athlete, meet, event
 meet.csv                     meet_id                                           Date, sport, venue altitude, nationals flag
 athlete.csv                  athlete_id                                        Gender; no names in public export
 team.csv                     team_id                                           Institution / club label
 athlete_team_association.csv (athlete_id, team_id)                             Roster membership by season
 running_event.csv            running_event_id                                  Event name and distance
 sport.csv                    sport_id                                          XC, indoor/outdoor track, road
 course_details.csv           (meet_id, running_event_id, gender)               Weather, grade, measured length
 joined.csv                   result_id                                         Denormalized merge of result, meet, team, athlete, course
Table 26: NRCD public export tables (v2.1.0: 143,868 approved results, 31,351 athletes with ≥ 1 result, 1,423 meets, 190 teams).
Only approved=True meets and finishers are released.



 File                                   Key fields
 athlete.csv                            athlete_id, gender
 athlete_team_association.csv           athlete_id, team_id
 meet.csv                               meet_name, start_date, meet_city, meet_state, altitude, sport_id, nirca_only, regionals, nationals
 result.csv                             athlete_id, meet_id, running_event_id, result_time, grade, wind; relay athlete_id_2 to 4 and splits
 running_event.csv                      event_name
 sport.csv                              sport_name
 team.csv                               team_name, region, city, state
                                               Table 27: Public-export key fields (relational tables).



     File                      Key fields
     course_details.csv        elevation_gain, elevation_loss, estimated_course_distance, date_of_event, temperature, dew_point,
                               humidity, barometric_pressure, wind_speed, weather_conditions, altitude
     joined.csv                Denormalized key fields from result, meet, team, athlete, and course tables; wind, result_time, grade, relay IDs/splits
                                                         Table 28: Public-export key fields


        from nrcd.standardize import format_time, standardize_xc

        std = standardize_xc(
            "24:10",
            gender="F",
            reported_distance="6k",       # alt: 6.2, "6.2", reported_distance_m=6000
            distance_unit="km",             # alt: "mi"; or pass *_distance_m in meters
            actual_distance=6.2,            # alt: actual_distance_m=6200
            temperature=78, dew_point=70, # °F default; alt: temp_unit="C"
            elevation_gain=120,
            elevation_loss=120,
            grade_input="m",                # alt: "feet", or omit for % grade
            target_distance=6000,           # alt: "6k", "6000m", target_distance_m=6000
        )
        print(format_time(std)) # e.g. 21:45.67 on standardized 6 km


H.1         Training load, aerobic fitness, and recovery                         tapers: about two weeks with 41 to 60% volume reduction while
            markers                                                              maintaining intensity yields measurable performance gains [8].
                                                                                    Aerobic capacity: Meet results do not encode lab- or field-
Training volume and periodization: Weekly mileage, intensity
                                                                                 derived fitness such as 𝑉¤ O2 max , running economy, or lactate and
distribution, taper length, and recency of hard sessions all influence
                                                                                 ventilatory thresholds, even though these traits explain much of the
race readiness on a given weekend [68]. Longer horizons matter too:
                                                                                 spread in endurance performance [5]. Standardized times, therefore,
summer base miles, off-season work, and pre-season preparation
                                                                                 conflate a one-day outcome with an unobserved aerobic profile built
predict in-season performance in collegiate distance runners, not
                                                                                 over months of training.
just the prior week [37]. Meta-analytic evidence supports structured

NRCD: An Open Database of Collegiate Running with Unified Performance Standardization                              CIKM ’26, November 07–11, 2026, Rome, Italy


   Heart-rate variability: HRV from wearables or morning resting                    schedule disruption, can impair performance independently of fit-
measures is used to flag autonomic recovery and training readiness                  ness and overlaps with RED-S pathways in women (Section H.14.4)
across multi-week blocks [63]. NRCD has no HRV, sleep-stage, or                     and men (Section H.15) [44]. NRCD records no dietary logs, body
training-log fields, so day-to-day freshness is latent even when                    mass on race day, or supplement use; two athletes with identical
meet dates are known.                                                               standardized times may differ in prerace carbohydrate loading or
   Body composition: Seasonal changes in body mass and lean                         micronutrient status (e.g. iron, vitamin D).
mass shift running economy even when aerobic fitness is stable [29].
NRCD does not record weight, body-fat percentage, or composition                    H.6     Caffeine and legal ergogenic aids
scans.                                                                              Caffeine is widely used in collegiate racing and can improve en-
   NRCD records when athletes raced, not how they trained before-                   durance performance at moderate doses, independent of weather
hand, their underlying aerobic capacity, or their recovery state that               and grade corrections [22, 72]. Beetroot nitrate, sodium bicarbon-
week; two athletes with identical standardized times may differ                     ate, and other legal aids show smaller or event-specific effects in
sharply in summer training load, 𝑉¤ O2 max , HRV, glycogen stores,                  position-stand summaries [72]. NRCD stores no supplement timing
and neuromuscular readiness.                                                        or dose fields, so identical standardized times may reflect different
                                                                                    prerace ergogenic protocols.
H.2      Within-season race frequency and
         cumulative fatigue                                                         H.7     Hydration, dehydration, and
Meet density over the prior two to three weeks is distinct from                             exercise-associated cramping
chronic training load: repeated competitions compress recovery                      Fluid deficits can raise cardiovascular strain and degrade endurance
even when weekly mileage is unchanged [30, 54]. NRCD lists every                    performance in warm conditions, especially when athletes under-
finisher time but not how many races an athlete started in the sur-                 drink relative to sweat loss [72]. Exercise-associated muscle cramp-
rounding fortnight, so short-term staleness and fixture congestion                  ing (EAMC) during hard mass-start XC is often attributed to de-
are latent when interpreting a single slow result or a within-season                hydration or sodium loss, but prospective endurance studies find
improvement slope (Section A.3).                                                    cramping more closely associated with higher running intensity,
                                                                                    prior cramp history, and neuromuscular fatigue than with abnor-
H.3      Injury and illness                                                         mal serum electrolytes or greater body-mass loss at the time of
Acute and overuse injuries alter biomechanics, limit training con-                  cramp [66, 65, 50]. NRCD does not record fluid intake or cramp
tinuity, and often appear in meet data as DNS/DNF rather than                       events; a single slow finish time cannot distinguish cramp-shortened
slow finish times [51, 52]. Since NRCD only records finish times,                   effort from fitness limits. Heat standardization adjusts expected
this is not taken into account. Prospective cohort studies link rapid               thermal stress but not hydration behavior.
weekly distance progression (for example, >30% week over week)
to elevated hazard of patellofemoral pain, iliotibial band syndrome,                H.8     Travel and jet lag
and related distance-running injuries [52]. Upper-respiratory ill-                  Long-haul travel induces travel fatigue (discomfort, mild hypoxia,
ness, concussion return-to-play protocols, and subclinical illness                  disrupted routines) and, when crossing multiple time zones, jet lag
similarly decouple observed performance from underlying capacity.                   (circadian misalignment, sleep disruption, gastrointestinal symp-
Without injury logs or training diaries, latent health state remains                toms) [33]. Controlled studies report impaired sprint and inter-
unobserved.                                                                         mittent endurance performance for several days after eastward
                                                                                    transmeridian flights, with larger effects than westward travel of
H.4      Sleep                                                                      equal duration [19]. Even same-day car trips to regional meets can
Sleep loss is common before competition and can impair sport-                       shorten sleep and disrupt prerace fueling [33, 72]. Travel therefore
specific performance, cognitive function, and autonomic balance                     remains a latent performance modifier for away meets throughout
even when maximal strength tasks are preserved [20]. Partial sleep                  the season. XC validation and within-season improvement sum-
restriction elevates perceived exertion and slows decision-relevant                 maries in the main text exclude NIRCA nationals, which partially
processing, both relevant to mass-start XC and tactical track races.                limits how much travel confounds those checks; it does not remove
NRCD has no sleep-duration or sleep-quality fields; late-night travel,              travel effects on regular-season results. NRCD encodes meet and
exam weeks, and early bus departures for away meets are invisible                   team location but not hours in transit or arrival time relative to
confounders.                                                                        race start.

H.5      Nutrition and energy availability                                          H.9     Academic load and student-athlete time
Carbohydrate availability, pre-race fueling, and day-of-meet energy                         demands
intake influence glycogen stores, perceived exertion, and late-race                 NCAA student-athletes report median in-season commitments near
pace regulation. Joint position statements recommend individual-                    66.5 hours per week combined across athletics and academics [46],
ized plans for macronutrient timing, recovery nutrition, and safe                   with exam periods, lab deadlines, and missed class time adding
supplementation [72]. Low energy availability, whether from inten-                  stress independent of training load. Systematic reviews document
tional restriction, poor meal access on travel weekends, or academic                elevated depression and anxiety prevalence relative to non-athlete

CIKM ’26, November 07–11, 2026, Rome, Italy                                                                                           Karr et al.


students, often under-reported because of stigma and performance         H.14.1 Menstrual-cycle phase and endogenous hormones. Fluctua-
culture [4]. Cognitive fatigue and all-nighter study sessions can        tions in oestradiol and progesterone across the menstrual cycle can
blunt race-day effort regulation even when physical training is          alter substrate use, thermoregulation, and perceived exertion. A
unchanged. NRCD links athletes to institutions but not to course         2020 meta-analysis of eumenorrheic women found a trivial average
schedules, GPA pressure, or academic calendar events. Additionally,      reduction in endurance and strength performance in the early follic-
several NIRCA clubs are student run, meaning that certain runners        ular phase relative to other phases (median pooled effect ≈ −0.06),
also need to deal with race-day logistics.                               with low study quality and large between-study heterogeneity [41].
                                                                         The largest phase contrast (early vs. late follicular) remained small
H.10       Circadian rhythm and time of day                              (effect ≈ −0.14). Population guidelines by cycle phase are therefore
Morning versus afternoon start times shift core temperature, hor-        not supported; individual tracking is recommended when perfor-
mone profiles, and perceived effort even when weather metadata           mance matters. NRCD stores no cycle phase, hormonal contracep-
are held constant [34]. time_of_event is stored for comprehensive-       tive status, or symptom diary fields, so cycle-aligned meet dates are
era rows, but standardization does not adjust for circadian phase;       an unobserved confounder for within-woman season trajectories.
a cool 8:00 am race and a warm 4:00 pm race on the same course
                                                                         H.14.2 Menstrual symptoms and race availability. Cycle-related
are not equated for body-clock effects. Travel-related circadian
                                                                         symptoms can affect performance even when laboratory tests of
disruption is covered separately (Section H.8).
                                                                         “phase” show only trivial mean shifts. In a survey of 6,812 exercising
H.11       Precipitation, footing, and solar load                        women (Strava cohort), 84 to 91% reported cramps, fatigue, mood
                                                                         changes, or breast pain across the cycle; higher symptom burden
Rain, snow, mud, and saturated grass change grip and energy cost         predicted missing or altering training and missing competitions
in ways that temperature and dew point alone do not capture [35,         (odds ratios ≈ 1.07𝑡𝑜1.09 per unit on a 54-point symptom index) [10].
57, 77]. Comprehensive-era exports may include precipitation fields      For NRCD, this matters in two ways: (i) a slow time may reflect
from OpenWeather, but the standardization pipeline does not apply        symptom-limited effort rather than fitness, and (ii) women who
a footing factor; wet-course effects remain in the residual (Sec-        skip meets during symptomatic weeks are censored from the dataset
tion H.13). Direct solar radiation and UV exposure on open courses       (finisher-only export), biasing observed improvement rates and
add radiant heat load beyond the heat-index surrogate used for           participation counts. DNS/DNF rows are absent, so symptom-driven
air temperature and humidity [9, 79]. Cloud cover and UV index           non-starts are invisible.
are sometimes present in the course details but are not part of the
published adjustment formulas.                                           H.14.3 Iron deficiency and anemia. Iron deficiency is more preva-
                                                                         lent in female than male endurance athletes (often cited 15 to
H.12       Altitude acclimatization                                      35% vs. 3 to 11% in training populations) because of menstrual
Venue altitude enters through Péronnet-style corrections (main           losses, lower dietary intake, foot-strike hemolysis, and exercise-
text), but days at elevation before the race are not modeled [55, 12].   induced inflammation [69, 11]. Even without anemia, low ferritin
An athlete who lives or trains at altitude for weeks differs from one    can reduce 𝑉¤ O2 max and increase fatigue [11]. NRCD has no ferritin,
who drives to a mountain meet the morning of the race, even at the       hemoglobin, or supplementation fields; two women with identical
same starting line and barometric pressure. NRCD encodes meet            standardized XC times may differ in oxygen-carrying capacity.
elevation, not acclimatization history.
                                                                         H.14.4 Low energy availability and menstrual dysfunction (RED-S).
H.13       Footwear and surface conditions                               Relative energy deficiency in sport (RED-S) arises when energy
                                                                         intake does not cover exercise and physiological needs. It impairs
Shoe mass, cushioning, plate stiffness, and spike length alter econ-
                                                                         metabolic rate, bone health, immunity, cardiovascular function,
omy and traction; roughly 1% higher metabolic cost per 100 g added
                                                                         and menstrual function in women [44]. Functional hypothalamic
mass slows time trials proportionally [29]. Compliant surfaces (mud,
                                                                         amenorrhoea and oligomenorrhoea are common warning signs
saturated grass, snow, ice) dissipate elastic energy and raise stabi-
                                                                         in female distance runners and can precede stress fractures and
lizer demand [35, 57, 75, 38, 28]. Precipitation-specific effects are
                                                                         prolonged performance plateaus. RED-S is not captured by meet
discussed in Section H.11. Meet results record neither footwear
                                                                         times; affected athletes may race poorly, reduce start frequency,
model nor spike choice nor post-race soil moisture.
                                                                         or leave the sport entirely. Coaches and clinicians screen with
                                                                         energy-availability and menstrual-history tools that NRCD does
H.14       Gender-specific factors in women
                                                                         not contain.
NRCD standardizes times with gender-specific Riegel exponents
and separate XC target distances (6 km women, 8 km men), but does        H.14.5 Oral contraceptives and hormonal contraception. Many col-
not encode physiology that disproportionately affects women. For         legiate women use combined oral contraceptives (OCPs), which
equity research using NRCD, within-gender modeling is essential;         suppress ovulation and create “pseudo-phases” of synthetic es-
pooling or comparing raw seconds across genders without distance         trogen and progestin distinct from the natural cycle [18]. A 2020
conversion remains inappropriate. The subsections below summa-           meta-analysis found OCP users may perform slightly worse on
rize latent factors documented primarily in women that can shift         average than naturally menstruating women, but the group effect
race-day performance or race availability independently of weather,      is trivial and highly variable; performance was stable across OCP
grade, or altitude.                                                      consumption vs. withdrawal weeks [18]. NRCD does not record

NRCD: An Open Database of Collegiate Running with Unified Performance Standardization                               CIKM ’26, November 07–11, 2026, Rome, Italy


contraceptive type or timing, so researchers cannot stratify by hor-                their own effort to pace a teammate toward a PR or fill a supporting
monal profile.                                                                      team-scoring role; that choice is invisible in one finisher time and
                                                                                    can bias within-season improvement rates (Section A.3), separate
H.14.6 Implications for women’s XC in NRCD. Women constitute
                                                                                    from the within-race tactics in Section H.16. Spectators (family,
39.4% of unique athletes in the NRCD export (12,364 women vs.
                                                                                    friends, and home-club supporters) can further raise arousal and
18,987 men; 36.2% of result rows) and show larger raw-to-standardized
                                                                                    perceived support, interacting with academic stress (Section H.9)
variance compression than men (51.1% vs. 35.4% median cross-meet
                                                                                    and away-meet travel (Section H.8). Standardization cannot correct
SD reduction), driven mainly by distance normalization rather than
                                                                                    for who chose to start, if they got excited for nationals, or whether
larger weather swings. Gender-stratified validation in the main
                                                                                    they raced for a personal outcome vs. a teammate’s PR.
resource reflects this. Analyses that treat standardized times as
complete fitness proxies for women should explicitly acknowledge
                                                                                    H.18     Course geometry beyond aggregate grade
menstrual physiology, iron status, energy availability, and symptom-
driven meet absence as unmeasured moderators [41, 10, 44].                          Recorded gain/loss and measured length summarize certain course
                                                                                    features, but not turn frequency, terrain, or choke points. Uneven
H.15      Latent factors in men’s physiology                                        micro-terrain raises energy cost by several percent even on modest
                                                                                    height variation [75]; footing effects (Section H.13) can add further
Men constitute 60.6% of unique athletes in the export and 63.8% of
                                                                                    separation between courses with identical elevation metadata.
result rows, yet meet times do not encode male-specific physiology
either. Endogenous testosterone and training-response differences
                                                                                    H.19     Officiating, timing, and wind on
between men and women are summarized in recent consensus
work [31, 5]. Iron deficiency without anemia is common in recre-                             non-sprint track events
ationally active men, not only women, and can limit aerobic capac-                  Photo-finish latency, course-cutting penalties, and starter variability
ity [69, 11]. Low energy availability and RED-S also occur in male                  introduce measurement error unrelated to fitness. Wind readings
distance runners (bone stress, hormonal suppression, performance                    exist for sprints and jumps where recorded, but middle-distance
decline) but are under-screened relative to women’s sport [44, 6].                  track races often lack per-lane wind metadata; non-sprint wind
Gender-stratified modeling remains essential; these gaps mean stan-                 corrections are not applied in NRCD [36, 60].
dardized men’s times still confound latent health and hormonal                         Researchers using NRCD for causal or predictive modeling
state with environment-adjusted performance.                                        should treat standardized times as environment-adjusted
                                                                                    outcomes and explicitly model or bound the latent factors
H.16      Psychology, pacing, and race tactics                                      above.
Effort is regulated anticipatorily from expected duration, prior ex-
perience, and afferent feedback [74]; championship stakes, team-
scoring position, and rivalry meets further shift risk tolerance and
early surges. Running in a pack reduces effective wind resistance
and aerobic demand compared with leading or racing alone [58,
27], distinct from sit-and-kick or surge tactics. Mass-start XC is
tactically heterogeneous: World Championships analyses show pos-
itive (fade) pacing for most finishers, with medalists separating
only late [26, 25]. Hill surges, lane congestion, and mid-race posi-
tion change instantaneous speed in ways we cannot capture [27].
NRCD stores one aggregate time per result, not splits, pack position,
or within-race tactical profile. Field depth, course familiarity, and
home-context effects are selection issues (Section H.17).

H.17      Selection and roster composition
Who appears in NRCD depends on club vs. varsity thresholds at a
given university, athletes choosing to DNS, and self-selection [1,
32]. A fast time from a thin roster meet is not exchangeable with
a depth-loaded invitational. Competitive field quality shifts early
pace and risk taking even when an athlete’s fitness is unchanged [25,
27]. Athletes who train on or know a course, or compete near home
with familiar travel and support, may gain an edge not captured by
weather and grade metadata [16, 77]. Meet-level regionals and
nationals flags (Section E) mark post-season championship con-
text but do not encode race-day hype: crowd energy, broadcast pres-
sure, and “big-meet” arousal can lift or disrupt performance beyond
weather and grade adjustments, and often align with the nationals-
heavy career PRs in Section B. Club runners sometimes sacrifice


