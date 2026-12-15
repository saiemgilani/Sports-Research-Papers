<!-- source: library/preprints/arXiv/2026/2026 - Street-scale Wet-Bulb Globe Temperature modelling for marathon heat-risk management - Singh et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.19137 -->
<!-- authors: Manmeet Singh, Naveen Sudharsan, Harsh Kamath, Harmony Guercio, Joshua Durkee -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-15; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Street-scale Wet-Bulb Globe Temperature modelling for marathon heat-risk management

                                                 Street-scale Wet-Bulb Globe Temperature modelling for marathon
                                                                       heat-risk management
                                                 Manmeet Singh1,* , Naveen Sudharsan2 , Harsh Kamath2 , Harmony Guercio1 , and Joshua
                                                                                        Durkee1
arXiv:2612.19137v1 [physics.ao-ph] 6 Dec 2026




                                                1
                                                    Department of Earth, Environmental, and Atmospheric Sciences, Western Kentucky University, Bowling
                                                                                             Green, KY, USA
                                                           2
                                                             Jackson School of Geosciences, The University of Texas at Austin, Austin, TX, USA
                                                                            *
                                                                              Corresponding author: manmeet.singh@utexas.edu


                                                                      Preprint submitted to Environmental Research: Health


                                                                                                 Abstract
                                                           Exertional heat illness is a leading medical risk at mass-participation marathons, and race
                                                       medical teams act on wet-bulb globe temperature (WBGT) measured at a few points along
                                                       the course. Street-scale radiation models could map heat stress between those points but have
                                                       not been tested against these meters. We evaluated the graphics-processor implementation of
                                                       the Solar and Longwave Environmental Irradiance Geometry model (SOLWEIG-GPU) against
                                                       WBGT from five course stations of the Bank of America Chicago Marathon on five race days
                                                       (2022–2026; 178 station-hours) and against the risk categories of the American College of Sports
                                                       Medicine (ACSM). Forced by a global atmospheric reanalysis alone, the model read 3.9 °C
                                                       too cold (root-mean-square error, RMSE, 4.5 °C). Forcing it with each station’s temperature,
                                                       humidity and wind reduced the bias to −1.52 °C (RMSE 1.9 °C) at the surveyed tripod positions,
                                                       against −1.86 °C at the logged coordinates 4–26 m away. A natural wet-bulb formulation (+0.5
                                                       °C), aligned averaging periods (+0.4 °C) and sun–shade matching (+0.3 °C) reduced the bias to
                                                       −0.3 °C (95% interval −0.6 to 0.0 °C; RMSE 1.5 °C). All 15 high-risk station-hours (WBGT 23–28
                                                       °C) fell on one race morning, six of them within 0.5 °C of the threshold. The reanalysis-forced
                                                       model flagged none, the sensor-forced model 2 and the corrected model 13 (95% interval 60–98%)
                                                       with 1 false alarm, a ranking that held for thresholds of 22.5–24 °C; an open-field point model
                                                       flagged all 15 with 10 false alarms. Street geometry alone did not reproduce differences between
                                                       stations, which were driven by local meteorology. At midday, building and tree shade lowered
                                                       WBGT by about 2.5 °C relative to open, sunlit ground. Street-scale WBGT modelling can
                                                       support marathon heat-risk management if driven by local meteorology and carefully matched
                                                       to sensor positions and averaging periods.
                                                        Keywords: heat stress, exertional heat illness, wet-bulb globe temperature, marathon, mean
                                                        radiant temperature, urban microclimate


                                                1      Introduction
                                                Heat is a leading environmental threat to the health of endurance runners. Exertional heat illness,
                                                including heat stroke, is a major medical concern in endurance sport, and it can occur even in cool
                                                conditions (Roberts 2006; Armstrong et al. 2007; Roberts et al. 2023). At mass-participation races,
                                                medical encounters and exertional heat stroke rise as the wet-bulb globe temperature (WBGT)


                                                                                                      1
increases (Roberts 2010; Breslow et al. 2021; Schroeder et al. 2023), and running performance
declines (Ely et al. 2007; Vihma 2010). Race medical teams therefore monitor WBGT on race day.
They tie alert levels, and decisions to slow, shorten or cancel a race, to risk categories such as those
of the American College of Sports Medicine (ACSM): low below 18 °C, moderate at 18–23 °C, high
at 23–28 °C and very high above 28 °C (Armstrong et al. 1996).
     WBGT combines natural wet-bulb, black-globe and air temperatures (Yaglou and Minard 1957;
ISO 2017). It responds to humidity, radiation and wind, but readings depend on instrument and
siting details (Budd 2008). Portable monitors read differently from reference instruments, and
some, such as the Kestrel heat-stress meters used here, calculate the natural wet bulb from onboard
sensors rather than measuring it with a wetted wick (Cooper et al. 2017; Kestrel Instruments
2026), and WBGT varies with the surface and surroundings of a site (Pryor et al. 2017). Where no
meter is present, WBGT is computed from meteorology. The physically based model of Liljegren et
al. (2008) is the usual choice (Lemke and Kjellstrom 2012), and simplified approximations are biased
relative to explicit calculation (Grundstein and Cooper 2018; Kong and Huber 2022). Explicit point
models have been applied cell by cell to reanalysis to produce gridded WBGT (Kong and Huber
2022), related approaches underpin global WBGT products (Brimicombe et al. 2023), and WBGT
forecasts are now issued from numerical weather prediction (Clark et al. 2024). They represent an
open, sunlit site, however, and ignore the shade, sky view and reflected heat that shape a runner’s
exposure on a city street.
     A marathon course is not one site. At the Bank of America Chicago Marathon, Suriano et
al. (2026) measured WBGT at five course stations in 2022–2024. They found statistically and
practically significant differences between stations, up to 2.6 °C in mean absolute difference during
the race and up to 9.3 °C at single time steps, and concluded that multiple stations are needed
to capture course variability. A few fixed stations still leave most of a 42 km course unobserved.
Thorsson et al. (2021) reached a related view at a half marathon in Gothenburg, comparing WBGT
with a radiation-based index as a screening tool for heat-related casualties.
     Street-scale radiation models could fill those gaps. SOLWEIG computes 3D shortwave and
longwave fluxes and the mean radiant temperature (Tmrt) from surface models of buildings and
vegetation (Lindberg et al. 2008; Lindberg and Grimmond 2011; Lindberg et al. 2016). It has been
evaluated against measured Tmrt (Gál and Kántor 2020), and shade is the main control on spatial
differences in daytime pedestrian radiant load, while longwave emission from surrounding surfaces
makes up most of the Tmrt budget (Middel and Krayenhoff 2019). Spatial heat-stress modelling
has informed marathon planning, notably for Tokyo 2020 (Honjo et al. 2018; Kosaka et al. 2018;
Vanos et al. 2019). SOLWEIG-GPU runs SOLWEIG on graphics processors at metre resolution
over city-scale domains, outputting Tmrt and the Universal Thermal Climate Index (UTCI; Bröde
et al. 2012) (Kamath et al. 2026a; see also Zonato et al. 2026). Version 2 adds WBGT (Kamath
et al. 2026b), through a scheme developed for the present application (section 2.4). How well its
WBGT matches the meters that race medical teams use, and whether it assigns the right risk
category, has not been tested.
     This study evaluates SOLWEIG-GPU WBGT against the five Chicago Marathon course stations
on five race days, 2022–2026. We first ask how accurately the model reproduces observed WBGT
when it is driven by reanalysis and when it is driven by the course sensors’ own meteorology. We
then examine what causes the remaining error, separating model physics and forcing from the way
model cells are matched to sensors in space and time. Because race medical decisions rest on risk
categories rather than on mean errors, we test whether the model assigns the correct ACSM category
and whether it adds skill over the point WBGT models that underpin current gridded products.
Finally, we test whether street geometry alone reproduces the differences between stations reported
by Suriano et al. (2026), and map the radiant pattern of WBGT across the course on the 2026 race

                                                   2
day, the hottest in the record.


2     Materials and methods
2.1    Study sites and observations
We evaluate the model at five WBGT sensors on the Chicago Marathon course over five race days:
9 Oct 2022, 8 Oct 2023, 13 Oct 2024, 12 Oct 2025 and 11 Oct 2026. The sensors are the finish-line
station (FC, Grant Park) and four on-course sites (AS5, AS11, AS15 and AS18; table 1). They
logged air temperature, relative humidity, wind speed and WBGT every 5 min, from about 05:30
local time until the last runners had passed (up to about 16:00 at the finish). The network and
its 2022–2024 records are described by Suriano et al. (2026); the 2025 record comes from the same
network. The 2026 record was collected by the Western Kentucky University (WKU) field team; its
wind data were lost. Site photographs from 2026 show Kestrel 5400 heat-stress meters on tripods
about 1.5 m above open pavement, placed in sun where possible. These meters use a 1-inch (25 mm)
black globe and calculate natural wet bulb and WBGT from onboard air-temperature, humidity,
pressure, globe and wind sensors (Kestrel Instruments 2026). The field team also surveyed the
tripod coordinates, which lie 4–26 m from the coordinates recorded with the 2022–2025 observations
(table 1). We assume the same positions for 2022–2025, because the sites are fixed course locations.
    Hourly observed WBGT is the mean of the 5-min samples whose timestamps fall in that clock
hour. Hours with fewer than three samples are dropped, leaving 178 station-hours. The number of
hours differs between stations (table 1) because each station stopped recording once the last runners
had passed it: aid stations are numbered along the course, so AS5, near the start, has the shortest
record and the finish (FC) the longest. Observed hourly WBGT ranged from 5.4 to 25.5 °C.
    Table 1 Course WBGT sensors at their surveyed tripod positions, their setting in the 1 m
rasters, and evaluated station-hours

                                                             Setting in the 1     Hours evaluated,
Sensor              Latitude (°N)        Longitude (°W)      m rasters            2022–26
FC                  41.8744              87.6192             Open ground          46
                                                             beside Grant
                                                             Park tree rows;
                                                             towers up to 263
                                                             m within 1 km
AS5                 41.9467              87.6424             Open ground;         22
                                                             buildings up to
                                                             165 m within 1
                                                             km
AS11                41.8791              87.6569             Open ground;         32
                                                             buildings up to
                                                             131 m within 1
                                                             km
AS15                41.8627              87.6614             Open ground;         36
                                                             buildings up to
                                                             68 m within 1 km




                                                   3
                                                              Setting in the 1    Hours evaluated,
Sensor              Latitude (°N)        Longitude (°W)       m rasters           2022–26
AS18                41.8311              87.6234              Open street; the    42
                                                              logged point, 26
                                                              m away, lies
                                                              under 17 m of
                                                              tree canopy in
                                                              the raster


2.2    Static inputs and model domain
Each sensor has its own 2 km × 2 km domain at 1 m resolution, centred on its logged coordinates;
the surveyed position lies within 30 m of the centre. The domain is large enough to include the
downtown towers that shade FC, AS11 and AS15. The domains are cut from city-wide Chicago
rasters (19,385 × 28,235 cells, UTM zone 16N): a building-plus-terrain surface model, a bare-earth
elevation model and a tree-canopy height model, derived from the airborne lidar survey of Cook
County, Illinois, flown in 2017 for the US Geological Survey 3D Elevation Program (IL 4-County
Cook 2017; public domain; U.S. Geological Survey 2019). Land cover is not used.
    We run SOLWEIG-GPU 2.0.1 (Kamath et al. 2026b), which corrects vegetation shadow patches
and the wall surface-temperature slope of earlier releases. Each domain is a single 2000 × 2000 tile.
Wall heights and aspects are computed once per domain on the CPU, and sky-view factors once
on the GPU (patch option 2), then reused for every configuration and day. Each run saves hourly
Tmrt, UTCI, WBGT and shadow rasters. The wind-coefficient and urban-heat-island options are
off. Runs used NVIDIA RTX PRO 6000 Blackwell GPUs and took about 1–2 min per domain-day.

2.3    Meteorological forcing
The two main forcing configurations differ only in where the near-surface meteorology comes from
(table 2); each is a 24 h file per sensor and race day in the own-met format of the Urban Multi-scale
Environmental Predictor (UMEP; Lindberg et al. 2018).
    ERA5-F is the reanalysis configuration. Every variable and hour comes from ERA5 (Hersbach
et al. 2020), taken from the Open-Meteo historical archive (Zippenfenig 2024) for Grant Park, which
returns the grid cell centred at 42.00 °N, 87.75 °W (elevation 185 m), about 18 km north-west of
the finish; the cell lies over land, with its eastern edge at the lakeshore: 2 m air temperature and
relative humidity, 10 m wind speed, surface pressure and downward shortwave radiation (Kdn). It
represents what a street-scale model can achieve where no local observations exist.
    SEN-F is the sensor-based configuration. During race hours, air temperature and relative
humidity are the hourly means of that sensor’s readings, and wind is the sensor’s wind where it was
logged; all other hours, and Kdn and pressure throughout, come from ERA5 as in ERA5-F. FC has
no sensor wind in 2025, so those hours carry ERA5 10 m wind. For 2026, whose sensor wind was
lost, race hours use the Weather Underground personal weather station West Loop – Old St. Pat’s
(station ID KILCHICA130; 41.879 °N, 87.643 °W; elevation 167 m), just east of AS11, averaged
hourly from 15 min data. It recorded near-calm air (0–0.8 m s−1 ), consistent with calm hours at
O’Hare and Midway airports, whereas ERA5 gave 2–2.5 m s−1 . In both configurations, wind is
floored at 0.5 m s−1 , the lower limit of the UTCI regression (Bröde et al. 2012).
    Two variants of SEN-F test individual inputs. SEN-F/NSRDB replaces the ERA5 Kdn with
global horizontal irradiance from the National Solar Radiation Database (NSRDB; Sengupta et


                                                   4
al. 2018a), using its PSM v4 GOES product at 2 km and 5 min resolution (Sengupta et al. 2018b)
at each sensor’s own cell, averaged to the same hourly convention as ERA5. It covers 2022–2025,
because NSRDB data for 2026 were not yet available. FC-COM applies the SEN-F file of the FC
station to all five domains, so that only buildings and trees differ between sites.
    Table 2 Model configurations, post-processing corrections and point-model baselines

Name                              Description                         Station-days
ERA5-F                            SOLWEIG-GPU forced entirely         25
                                  by ERA5 reanalysis
SEN-F                             SOLWEIG-GPU forced by each          25
                                  sensor’s air temperature,
                                  humidity and wind in race
                                  hours; ERA5 otherwise and for
                                  radiation and pressure
SEN-F/NSRDB                       SEN-F with Kdn from NSRDB           20 (2022–2025)
                                  satellite irradiance
FC-COM                            SEN-F of the FC station             25
                                  applied to all five sites
SEN-F, corrected                  SEN-F output with the four          25
                                  corrections TNWB, W2, SSM
                                  and TA (section 2.5)
LIL-SEN                           Liljegren point model, sensor       25
                                  weather, ERA5 radiation
LIL-ERA5                          Liljegren point model, ERA5         25
                                  only
LIL-MDW                           Liljegren point model, Midway       20
                                  Airport weather, ERA5
                                  radiation (supplementary
                                  material)


2.4    WBGT in SOLWEIG-GPU
SOLWEIG-GPU computes WBGT at every cell and hour from the modelled Tmrt and the forcing
(Kamath et al. 2026b); the scheme was developed for this application. The wet-bulb temperature
Tw is the isobaric (thermodynamic) wet-bulb temperature computed from air temperature, relative
humidity and pressure with the method of Romps (2026), using the moist thermodynamics of
Warren (2025); it is uniform across the domain at each hour. The black-globe temperature Tg of a
standard 150 mm globe (emissivity ε = 0.95) follows from the globe heat balance, solved analytically
for Tg following Shonk et al. (2026):

                    εσ Tg4 + hcg Tg = εσ Tmrt
                                          4
                                              + hcg Ta ,      hcg = 6.3 u0.6 D−0.4
   with temperatures in kelvin, σ the Stefan–Boltzmann constant, globe diameter D = 0.15 m and
wind speed u floored at 0.15 m s−1 . WBGT then uses outdoor weights for sunlit cells and indoor
weights for shaded cells:


       WBGT = 0.7 Tw + 0.2 Tg + 0.1 Ta     (sunlit),       WBGT = 0.7 Tw + 0.3 Tg      (shaded)

                                                  5
   The scheme therefore resolves the radiant term (Tg) at street scale, while the wet-bulb term,
which carries 70% of the weight, is psychrometric and spatially uniform.

2.5   Evaluation and corrections
Model WBGT is the mean of the 3 × 3 cells around each surveyed tripod position, read at each
model hour; results at the logged coordinates are reported as a sensitivity test. We report mean
bias (model minus observed), RMSE and Pearson r. To explain the remaining SEN-F error, we
rebuild WBGT at each sensor from the saved Tmrt and forcing; the rebuild matches the model to
within 0.13 °C. We then apply four corrections, each on top of those before it:

   1. Natural wet bulb (TNWB). The meters report a natural wet bulb calculated from their
      sensors, not the psychrometric wet bulb of the model, so TNWB aligns the model’s wet-bulb
      definition with the meters’ convention rather than correcting a physical wick measurement.
      Tw is replaced by the wick energy balance of Liljegren et al. (2008): a wetted 7 mm × 25.4
      mm cylinder with emissivity 0.95, whose radiative environment is set by the cell’s Tmrt.
   2. Wind height (W2). Hours whose wind came from ERA5 are scaled from 10 m to the 1.5 m
      height of the tripods with a logarithmic profile (roughness length 0.5 m; factor 0.37).
   3. Sun–shade matching (SSM). The model is read at the median Tmrt of sunlit cells within 25
      m of the tripod, treating the sensor as sunlit. This bounds the remaining effect of sub-cell
      position error and shadow edges.
   4. Time alignment (TA). The hourly observed mean spans h:00–h:55, so it is compared with the
      mean of model hours h and h+1.

   TNWB and W2 change the physics and the forcing; SSM and TA change only how model and
observations are matched. The result is labelled SEN-F, corrected.

2.6   Point WBGT baselines and uncertainty
Two point-model baselines place the street-scale results in context. Both use the model of Liljegren et
al. (2008), the standard way of computing WBGT from meteorological data, which solves the energy
balances of a 50.8 mm black globe and a natural wet-bulb wick for an open, flat and fully exposed
site from solar radiation, its direct fraction and the solar zenith angle, with surface temperature set
to air temperature. LIL-SEN is driven by the same sensor meteorology as SEN-F: each sensor’s own
air temperature, humidity and wind (2026: the Weather Underground wind), with ERA5 global
and direct radiation. Because it differs from SEN-F only in ignoring buildings and trees, it isolates
what the street-scale geometry adds. LIL-ERA5 is driven by ERA5 alone (2 m temperature and
humidity, surface pressure and radiation at the same grid cell as ERA5-F, with 10 m wind scaled to
the 1.5 m tripod height). It mirrors how gridded WBGT products and forecasts are produced (Kong
and Huber 2022; Clark et al. 2024), and so represents the information available to race organisers
without course sensors; compared with ERA5-F, it shows whether a street-scale model helps when
only reanalysis is available. Baselines are evaluated at h:30, with ERA5 radiation averaged over
h to h+1, to match the hourly observed mean. LIL-MDW, driven by Midway Airport METAR
data, is reported in the supplementary material only, because the airport record lacks the 2025 race
morning; the airport records are in UTC and were converted to local time.
     Uncertainty is estimated with a block bootstrap. Whole station-days are resampled (2000
resamples, 25 blocks), because hours within a day are autocorrelated, and we report the 2.5th–97.5th
percentiles of bias, RMSE and r.


                                                  6
2.7   Risk categories and spatial tests
Each station-hour is assigned an ACSM distance-running risk category from observed and from
modelled WBGT: low (<18 °C), moderate (18–23 °C), high (23–28 °C) or very high (>28 °C)
(Armstrong et al. 1996). We report the share of hours placed in the correct category, the share under-
and over-classified, and how many observed high-risk hours each configuration identifies. Because
all high-risk hours fall on one morning, we give Clopper–Pearson 95% intervals for the detection
rate, resample the 2026 stations (5000 block-bootstrap resamples), and repeat the detection count
with the high-risk threshold set at 22.5, 23.0, 23.5 and 24.0 °C.
    To test whether the model reproduces differences between stations, we take, for each hour with
at least three stations reporting, every station’s departure from that hour’s cross-station mean,
observed and modelled, for SEN-F and for FC-COM. Finally, we run the whole Chicago raster
domain at 2 m for 11 Oct 2026 with the FC SEN-F file: 9,692 × 14,117 cells in 40 tiles of 2000 ×
2000 cells with a 200 m overlap, which took about 1.2 h on one GPU. Lake Michigan, the Chicago
River and areas without lidar have zero or lake-level elevation in the source rasters and are masked
(elevation below 177.5 m); land cells are unaffected, because lower terrain does not obstruct their
sky.


3     Results
3.1   Model skill under reanalysis and sensor-based forcing
The forcing dominates the error (table 3). ERA5-F reads 3.9 °C too cold on average (95% interval
−4.6 to −3.3 °C; RMSE 4.5 °C), and SEN-F reduces the bias to −1.5 °C (−1.8 to −1.3 °C; RMSE
1.9 °C). Every one of the 25 station-days improves (figure 1).
    Table 3 WBGT skill of SOLWEIG-GPU under the two forcing configurations (178 station-hours,
surveyed tripod positions)

                   Configuration    Bias (°C) [95% interval]   RMSE (°C)      r
                   ERA5-F           −3.9 [−4.6, −3.3]          4.5            0.91
                   SEN-F            −1.5 [−1.8, −1.3]          1.9            0.98

    The ERA5-F bias, averaged over all station-hours of each race, is largest on the clear, warm
races (−5.0, −4.9 and −5.4 °C in 2022, 2025 and 2026) and smallest on the cool 2023 race (−1.6
°C). SEN-F still reads cold, and its bias follows the weather in the same way: it is smallest in 2023
(−0.8 °C; air temperature 8–12 °C, variable cloud) and largest in 2025 and 2026 (−2.3 and −1.9 °C).
Read at the logged coordinates instead of the surveyed positions, SEN-F gives −1.86 °C (against
−1.52 °C) and an RMSE of 2.3 °C. The largest difference is at AS18, where the logged point falls
under tree canopy in the raster while the tripod stands in open street (station bias −2.6 °C at the
logged point and −1.7 °C at the tripod).

3.2   Attribution of the remaining cold bias
The four corrections take the SEN-F bias from −1.5 to −0.3 °C (figure 2), with physics and matching
contributing about equally.
    The choice of radiation source matters little at the sensors. SEN-F/NSRDB and SEN-F have
the same bias over 2022–2025 (−1.45 and −1.44 °C over 145 station-hours; RMSE 1.88 and 1.90
°C). The mean hourly change is at most 0.27 °C on any race day, including the partly cloudy 2024

                                                  7
Figure 1. Mean WBGT bias (model minus observed) by station and race day for SOLWEIG-GPU under
ERA5-F (grey) and SEN-F (blue) forcing, read at the surveyed tripod positions. Hourly means with at least
three 5 min samples.




                                                   8
race, when the two sources differ by up to 190 W m−2 in an hour. Radiation enters WBGT only
through the globe term, with a weight of 0.2.
    The SEN-F bias does, however, scale with sunshine. It is about −0.9 °C when Kdn is below
50 W m−2 and about −1.8 °C above that, which points to the radiation-sensitive parts of the
comparison: the wet bulb, the shade at the sensor cell and the wind that cools both.
    The natural wet bulb (TNWB) is the largest single term (+0.53 °C). At the sunlit tripod cells
the Liljegren wick sits 0.8 °C above the psychrometric wet bulb on average (range −0.5 to 3.4 °C),
and the gap grows in sun and calm air. Scaling the remaining ERA5 wind to sensor height (W2)
adds only 0.06 °C when pooled, because only FC in 2025 still carries ERA5 wind in race hours; its
importance shows in 2026, when a test run with ERA5 wind in place of the near-calm street-level
record gave a SEN-F bias of −2.5 instead of −1.9 °C. Sun–shade matching (SSM) adds 0.27 °C. At
the surveyed positions most sensor cells are sunlit at midday (about 75% of 12–15 h at FC, AS11
and AS18), but AS15 lies in modelled shade for most of the afternoon although its meter was in
sun; at the logged coordinates this term was 0.92 °C, so most of it reflected position error. Time
alignment (TA) adds 0.37 °C, because an hourly observed mean is centred near h:30, so that on a
warming morning a model snapshot at h:00 reads about 0.5 °C low.
    For SEN-F, corrected, the bias by year is +0.7, −0.1, −1.3, −0.8 and −0.1 °C (2022–2026), the
bias by station 0.0 to −0.4 °C, and the RMSE 1.5 °C. 2022 overshoots because its sensors logged
nearly calm air (0.6 m s−1 mean).




Figure 2. Cumulative attribution of the mean SEN-F bias over 178 station-hours (2022–2026). Each
correction is applied on top of those before it: TNWB (Liljegren natural wet bulb), W2 (reanalysis wind
scaled to the 1.5 m tripod height), SSM (sun–shade matching: median of sunlit cells within 25 m of the
tripod) and TA (time alignment: model averaged over h and h+1).



3.3   Comparison with point WBGT models
SEN-F, corrected, is the only configuration whose 95% interval includes zero bias, and it has the
lowest RMSE (figure 3). LIL-SEN is the best point model but reads warm (+1.1 °C, 95% interval
+0.7 to +1.5 °C; RMSE 1.9 °C). LIL-ERA5 reads cold (−0.8 °C; RMSE 2.3 °C) and, like ERA5-F,
tracks hourly changes least well (r = 0.91, against 0.95–0.98 for the others).


                                                  9
    The signs of the biases bracket the observations. The open-field point model assumes full sun,
an unobstructed sky and ground at air temperature, so it overstates the radiant load on a city street.
SEN-F read at the tripod cell still understates it, through the psychrometric wet bulb, the averaging
offset and residual shade. Once these are corrected, the street model lands on the observations. Its
RMSE gain over LIL-SEN is modest (1.5 against 1.9 °C, with overlapping intervals).
    Without local meteorology the order reverses. LIL-ERA5 (−0.8 °C) is much closer to the
observations than ERA5-F (−3.9 °C), although both are driven by the same reanalysis. ERA5-F
applies 10 m wind at sensor height, uses the psychrometric wet bulb, places several sensor cells in
modelled shade and compares a snapshot at h:00 with an hourly mean, and each of these makes
it colder; LIL-ERA5 scales the wind to the tripod height, uses a natural wet bulb, assumes full
sun and is evaluated at h:30. The street-scale geometry is therefore no substitute for local forcing:
driven by reanalysis alone, SOLWEIG-GPU is less accurate at the sensors than the simple point
model.




Figure 3. Mean WBGT bias with 95% block-bootstrap intervals (2000 resamples over 25 station-days) for
SOLWEIG-GPU under ERA5-F, SEN-F and SEN-F, corrected, and for the Liljegren point models LIL-SEN
and LIL-ERA5; RMSE on the right.



3.4   Risk categories
Observed WBGT placed 114 station-hours in the ACSM low category, 49 in moderate and 15 in
high; none reached very high. All 15 high-risk hours occurred on race day 2026, from 10:00 onward
at AS11, AS15 and AS18 and from 12:00 at FC; AS5 stopped reporting at 10:00 (figure 4).
    Table 4 Agreement with the observed ACSM risk category over 178 station-hours, and detection
of the 15 observed high-risk hours (WBGT 23–28 °C)

                                                                     High-risk
                 Correct          Under-              Over-          hours            False high-risk
Configuration    category         classified          classified     identified       hours
ERA5-F           64%              36%                 0%             0 of 15          0
SEN-F            75%              25%                 0%             2 of 15          0
SEN-F,           87%              9%                  4%             13 of 15         1
corrected
LIL-SEN          87%              2%                  12%            15 of 15         10
LIL-ERA5         84%              16%                 1%             12 of 15         1


                                                 10
    The cold bias has a direct safety consequence (table 4). ERA5-F would have reported low or
moderate risk for every high-risk hour of 2026, and SEN-F reported moderate risk for 13 of them.
SEN-F, corrected, identifies 13 of the 15, with 1 false high-risk hour. LIL-SEN identifies all 15 but
raises 10 false alarms, consistent with its warm bias, and LIL-ERA5 misses 3, with 1 false alarm.
    These counts rest on a single morning, and six of the 15 observed high-risk hours lie within
0.5 °C of the 23 °C threshold. The detection rate of SEN-F, corrected, has a Clopper–Pearson
95% interval of 60–98% (73–100% when the 2026 stations are resampled), and its two misses are
near-misses (22.85 °C against an observed 23.38 °C at AS18, and 22.90 °C against 23.19 °C at FC).
The ranking of the configurations holds when the threshold is moved between 22.5 and 24.0 °C
(table S5): ERA5-F detects none of the high-risk hours at any threshold and SEN-F at most 2,
SEN-F, corrected, detects 5–16 with 1–3 false alarms, and LIL-SEN detects all of them with 10–13
false alarms.




Figure 4. Hourly WBGT at the five course stations on race day, 11 Oct 2026, against the ACSM distance-
running risk categories (shading: low < 18 °C, moderate 18–23 °C, high 23–28 °C): observations (black),
SOLWEIG-GPU SEN-F (grey), SEN-F, corrected (blue) and LIL-SEN (green).



3.5   Differences between stations
Reproducing the differences between stations is harder than reproducing their average. Over 36
hours with at least three stations reporting (161 station-hours), the observed spread between stations
averages 2.0 °C (table 5).
    Table 5 Reproduction of station-to-station WBGT differences (departure from the hourly
cross-station mean; 36 h, 161 station-hours)

                Configuration    r of departures    Correct sign   Mean spread (°C)
                SEN-F            0.57               75%            1.7
                LIL-SEN          0.51               75%            1.8
                FC-COM           −0.06              50%            0.5
                ERA5-F           −0.03              50%            0.3

   SEN-F reproduces the size of the spread and part of its pattern, slightly better than LIL-SEN.
FC-COM, in which only buildings and trees differ between sites, has no skill: its departures are


                                                   11
uncorrelated with the observations and its spread is a quarter of the observed value. ERA5-F
behaves the same way, because its forcing is also common to all sites. The station differences
reported by Suriano et al. (2026) are therefore driven mainly by local air temperature, humidity
and wind, such as lakefront against inland sites, not by street geometry at the sensor cell. AS18 is
observed to be the warmest station in four of the five years, whereas FC-COM ranks AS11 warmest
and AS15, in modelled afternoon shade, coolest in every year.

3.6   Course-wide radiant pattern on race day 2026
Under the FC SEN-F forcing applied city-wide, the model separates sun from shade sharply but
varies little otherwise (figure 5). At 12:00 CDT, WBGT over open ground spans 18.4–21.4 °C
(5th–95th percentile; median 21.0 °C). The distribution is bimodal, with almost no cells between
19.4 and 20.8 °C. About 60% of open ground is sunlit (median 21.2 °C) and about 40% lies in
building or tree shade (median 18.7 °C). In the Loop, the street canyons north and west of Grant
Park are largely shaded at midday, while the lawns and plazas around the finish are fully exposed.
This sun–shade contrast of about 2.5 °C exceeds the mean spread between the five stations (2.0 °C)
and is invisible to the station network. The map is uncorrected SEN-F output under one forcing, so
its absolute values inherit the cold bias of section 3.1 and it lacks the lake-breeze and urban-heat
gradients behind the observed station differences; its value lies in the relative pattern.




Figure 5. WBGT at 12:00 CDT on race day, 11 Oct 2026, from SOLWEIG-GPU at 2 m under the FC
SEN-F forcing applied city-wide. (a) Whole raster domain with the five course stations at their surveyed
positions; (b) 3 km × 3 km around the finish (FC). Buildings grey; Lake Michigan, the river and areas
without lidar white.




                                                  12
4     Discussion
4.1   Implications for race-day heat-risk management
For runner safety, the key question is whether a model places conditions in the right risk category, not
only how small its mean error is. Forced by reanalysis, SOLWEIG-GPU would have under-classified
more than a third of station-hours and missed every high-risk hour on the hottest race day in the
record. Forced by the sensors but uncorrected, it still missed 13 of the 15. The point of a heat-stress
model on race day is to warn, so that error is the costly one. SEN-F, corrected, identified 13 of 15
high-risk hours with one false alarm, a balance between the missed warnings of the uncorrected
configurations and the over-warning of LIL-SEN. LIL-SEN is conservative: it always flagged high
risk when it occurred, but at the cost of 10 false alarms, which in practice could prompt unnecessary
pace warnings or course changes.
    These results support a division of labour. The course stations remain the reference for race-day
decisions (Suriano et al. 2026). A calibrated street-scale model could add three things: forecasts of
where and when high-risk conditions will first appear along the course, guidance on placing medical
tents, cooling and water stations in exposed segments, and identification of shaded segments where
runners and spectators could find relief. The 2.5 °C midday contrast between sun and shade in 2026
is about half the 5 °C width of an ACSM risk category, so shade can move conditions a substantial
part of the way from one category toward the next. These safety results come from a single hot
morning and should be confirmed over more race days.

4.2   Forcing quality
The forcing mattered more than any model change: moving from ERA5-F to SEN-F reduced the
bias by 2.4 °C and improved every station-day. Reanalysis misrepresents the near-surface air of a
city street on a race morning, and its 10 m wind applied at sensor height cools both the globe and
the wick. In 2026 the race morning was nearly calm, and the street-level wind record removed most
of that year’s remaining bias. Course networks that log WBGT should log wind at the same height,
and models should not be fed 10 m wind without correction. The ERA5 grid cell used here lies over
land, so lake contamination of the reanalysis is unlikely to explain the ERA5-F cold bias, but its
distance from the lakeshore course adds representativeness error, for example under a lake breeze.
The radiation source, by contrast, mattered little at the sensors: SEN-F/NSRDB and SEN-F gave
the same skill.

4.3   Matching the model to the sensor
How model cells are matched to meters matters as much as model physics. A 1 m model resolves
tree and building shadows sharply, so a few metres of position error can move a sensor between sun
and shade. Reading the model at the surveyed tripod positions instead of the logged coordinates,
4–26 m away, reduced the SEN-F bias from −1.86 to −1.52 °C; at AS18 the logged point fell under
tree canopy while the tripod stood in open street. Once the true positions were used, the remaining
SSM term shrank from 0.92 to 0.27 °C. TA adds a smaller, systematic offset, because an hourly
mean of 5 min readings is centred near h:30, not h:00. Together, position, SSM and TA moved
the bias by about 1.0 °C, against 0.6 °C for TNWB and W2. Evaluations of street-scale models
against point meters should report both, and we suggest they become standard practice, alongside
surveyed tripod coordinates and photographs. This echoes long-standing cautions that WBGT
readings depend on instrument and site (Budd 2008; Cooper et al. 2017; Pryor et al. 2017).



                                                  13
4.4   Natural wet bulb
SOLWEIG-GPU uses the isobaric wet-bulb temperature, which ignores the radiative heating and
wind-dependent ventilation of a natural wet-bulb wick. The Kestrel meters do not measure a wick
either: they calculate natural wet bulb from their onboard sensors, and a Kestrel unit read slightly
high against a reference instrument (mean absolute error 0.95 °C; Cooper et al. 2017). TNWB, the
largest single correction (+0.5 °C on average at the sunlit tripod cells), therefore mainly aligns the
model’s wet-bulb definition with the meters’ convention; it does not show which of the two is closer
to a true natural wet bulb, and part of the remaining cold bias may reflect meters that read high.
The direction of the correction is consistent with the finding that devices using a psychrometric
rather than a natural wet bulb tend to underestimate WBGT, especially at low wind speed (Cooper
et al. 2017). A natural-wet-bulb option in the model code would make model and meters directly
comparable; ours was an offline approximation that used the human-body Tmrt for a cylindrical
wick.

4.5   What a street-scale model adds
At the sensors, the gain over a point model is real but modest; SEN-F, corrected, is unbiased and has
a lower RMSE than LIL-SEN, but the intervals overlap. With reanalysis forcing alone the street-scale
model is less accurate than the point model, so its value depends on local meteorology. Between
stations, the model can help only with spatially varying forcing. FC-COM shows that the station
differences reported by Suriano et al. (2026) come mostly from near-surface meteorology. Driven
by one station, SOLWEIG-GPU maps where shade and sky view change the radiant load along
the course, but not the lake-breeze or urban-heat gradients. Coupling it to kilometre-scale urban
forcing, such as convection-allowing forecasts, urban-parameterised regional models or bias-corrected
gridded analyses, is the natural next step, and would support the race-week planning uses described
in section 4.1.

4.6   Limitations
The study has several limitations. The sample is small: five sensors and 178 station-hours with
one meter type, and all high-risk conditions fell on a single morning, with six of the 15 high-risk
hours within 0.5 °C of the threshold. The meters themselves calculate natural wet bulb and use a
25 mm globe corrected internally to the standard globe, and a Kestrel unit has been found to read
slightly high against a reference instrument (Cooper et al. 2017). Solar radiation was not measured
on site but taken from reanalysis or satellite retrievals; swapping one for the other changed WBGT
at the sensors by at most 0.27 °C, although the sensitivity may be larger at fully sunlit sites. The
natural wet-bulb and sun–shade corrections were applied after the model run rather than within
it, and the 2026 tripod positions were assumed for earlier years. A single Weather Underground
station of unknown exposure supplied the 2026 wind for all five sites. Building and tree heights
come from a single 2017 lidar survey, so buildings constructed since then are missing; trees are
treated as fully leafed; and the course-wide map averages the 1 m surface model to 2 m. Finally,
we evaluate exposure rather than health outcomes; linking modelled WBGT along the course to
medical-tent records is a natural extension.


5     Conclusions
Driven by ERA5 reanalysis alone, SOLWEIG-GPU reads WBGT at the Chicago Marathon course
stations 3.9 °C too cold, and is less accurate than a simple point model driven by the same reanalysis.

                                                  14
Sensor-based forcing reduces the bias to −1.5 °C and improves all 25 station-days, and reanalysis
wind applied at sensor height is a major error source in calm conditions, so WBGT networks should
log wind at sensor height. How the model is matched to the meters matters as much as its physics:
reading it at coordinates 4–26 m from the tripods adds 0.34 °C of cold bias, and with surveyed
positions, a natural wet bulb, sun–shade matching and aligned averaging periods the bias is −0.3
°C (95% interval −0.6 to 0.0 °C) with an RMSE of 1.5 °C.
    These steps decide whether the model is useful for safety. On the 2026 race day, SOLWEIG-GPU
identified none of 15 high-risk hours under ERA5-F, 2 under SEN-F and 13 under SEN-F, corrected
(95% interval 60–98%), with 1 false alarm, whereas an open-field point model identified all 15 with
10 false alarms. Under one common forcing the model does not reproduce the differences between
stations, which are driven by local meteorology. Course-wide heat-risk mapping therefore needs
spatially varying forcing alongside street geometry, which on its own lowers midday WBGT by
about 2.5 °C in shade.


Data availability statement
The course-sensor WBGT observations are available from the authors upon reasonable request.
Model outputs at the sensors, the forcing files, the evaluation tables and the analysis scripts will be
deposited in Zenodo on acceptance, and the DOI will be given in the published article. ERA5 data
are available from the Copernicus Climate Data Store, NSRDB data from the NREL Open Energy
Data Initiative on Amazon Web Services, and the lidar point clouds behind the Chicago surface
rasters from the US Geological Survey 3D Elevation Program (public domain).


Code availability
SOLWEIG-GPU 2.0.1 is open source under the GPL-3.0 licence and available from the Python
Package Index and GitHub (Kamath et al. 2026b). The forcing, evaluation, baseline, attribution
and figure scripts will be released with the Zenodo deposit.


Use of AI tools
Claude (Anthropic) was used to help write the data-processing and analysis scripts and to draft
and edit the manuscript text. The authors directed the analysis, checked the code and its outputs,
checked every reference against its Crossref, PubMed or publisher record, and take full responsibility
for the content.


Author contributions
Manmeet Singh: methodology, software, formal analysis, visualization, writing (original draft).
Naveen Sudharsan: methodology, software, formal analysis, visualization, writing (review and
editing). Harsh Kamath: methodology, software, formal analysis, visualization, writing (review
and editing). Harmony Guercio: investigation, data curation, writing (review and editing). Joshua
Durkee: conceptualization, investigation, resources, writing (review and editing).




                                                  15
Ethics statement
This study used environmental measurements only and involved no human participants, so ethical
approval was not required.


Acknowledgments
We thank the Western Kentucky University field team for collecting the course-sensor data and the
Bank of America Chicago Marathon for supporting the measurements.


Funding
This research received no specific grant from any funding agency in the public, commercial or
not-for-profit sectors.


Conflict of interest
The authors declare no competing interests.


References
Armstrong LE, Casa DJ, Millard-Stafford M, Moran DS, Pyne SW, Roberts WO (2007) American
College of Sports Medicine position stand: exertional heat illness during training and competition.
Med Sci Sports Exerc 39:556–572. https://doi.org/10.1249/MSS.0b013e31802fa199
    Armstrong LE, Epstein Y, Greenleaf JE, Haymes EM, Hubbard RW, Roberts WO, Thompson
PD (1996) American College of Sports Medicine position stand: heat and cold illnesses during
distance running. Med Sci Sports Exerc 28:i–x. PMID: 8970149
    Breslow RG, Collins JE, Troyanos C, Cohen MC, D’Hemecourt P, Dyer KS, Baggish A (2021)
Exertional heat stroke at the Boston Marathon: demographics and the environment. Med Sci Sports
Exerc 53:1818–1825. https://doi.org/10.1249/MSS.0000000000002652
    Brimicombe C, Lo CHB, Pappenberger F, Di Napoli C, Maciel P, Quintino T, Cornforth R, Cloke
HL (2023) Wet bulb globe temperature: indicating extreme heat risk on a global grid. GeoHealth
7:e2022GH000701. https://doi.org/10.1029/2022GH000701
    Bröde P, Fiala D, Błażejczyk K, Holmér I, Jendritzky G, Kampmann B, Tinz B, Havenith G
(2012) Deriving the operational procedure for the Universal Thermal Climate Index (UTCI). Int J
Biometeorol 56:481–494. https://doi.org/10.1007/s00484-011-0454-1
    Budd GM (2008) Wet-bulb globe temperature (WBGT)—its history and its limitations. J Sci
Med Sport 11:20–32. https://doi.org/10.1016/j.jsams.2007.07.003
    Clark J, Konrad CE, Grundstein A (2024) The development and accuracy assessment of wet
bulb globe temperature forecasts. Weather Forecast 39:403–419. https://doi.org/10.1175/WAF-D-
23-0076.1
    Cooper E, Grundstein A, Rosen A, Miles J, Ko J, Curry P (2017) An evaluation of portable wet
bulb globe temperature monitor accuracy. J Athl Train 52:1161–1167. https://doi.org/10.4085/1062-
6050-52.12.18
    Ely MR, Cheuvront SN, Roberts WO, Montain SJ (2007) Impact of weather on marathon-running
performance. Med Sci Sports Exerc 39:487–493. https://doi.org/10.1249/mss.0b013e31802d3aba


                                                16
    Gál CV, Kántor N (2020) Modeling mean radiant temperature in outdoor spaces, a comparative
numerical simulation and validation study. Urban Clim 32:100571. https://doi.org/10.1016/j.uclim.2019.100571
    Grundstein A, Cooper E (2018) Assessment of the Australian Bureau of Meteorology wet
bulb globe temperature model using weather station data. Int J Biometeorol 62:2205–2213.
https://doi.org/10.1007/s00484-018-1624-1
    Hersbach H, Bell B, Berrisford P, et al (2020) The ERA5 global reanalysis. Q J R Meteorol Soc
146:1999–2049. https://doi.org/10.1002/qj.3803
    Honjo T, Seo Y, Yamasaki Y, Tsunematsu N, Yokoyama H, Yamato H, Mikami T (2018) Thermal
comfort along the marathon course of the 2020 Tokyo Olympics. Int J Biometeorol 62:1407–1419.
https://doi.org/10.1007/s00484-018-1539-x
    ISO (2017) ISO 7243:2017 Ergonomics of the thermal environment — Assessment of heat
stress using the WBGT (wet bulb globe temperature) index. International Organization for
Standardization, Geneva
    Kamath HG, Sudharsan N, Singh M, Wallenberg N, Lindberg F, Niyogi D (2026a) SOLWEIG-
GPU: GPU-accelerated thermal comfort modeling framework for urban digital twins. J Open Source
Softw 11:9535. https://doi.org/10.21105/joss.09535
    Kamath H, Zonato A, Sudharsan N (2026b) SOLWEIG-GPU, version 2.0.1 [software].
https://github.com/nvnsudharsan/SOLWEIG-GPU/releases/tag/v2.0.1; version 2.0 archived at
Zenodo, https://doi.org/10.5281/zenodo.21081622
    Kestrel Instruments (2026) Kestrel 5400 Heat Stress Tracker. https://kestrelmeters.com/kestrel-
5400-heat-stress-tracker (accessed 22 Nov 2026)
    Kong Q, Huber M (2022) Explicit calculations of wet-bulb globe temperature compared with
approximations and why it matters for labor productivity. Earth’s Future 10:e2021EF002334.
https://doi.org/10.1029/2021EF002334
    Kosaka E, Iida A, Vanos J, Middel A, Yokohari M, Brown R (2018) Microclimate variation
and estimated heat stress of runners in the 2020 Tokyo Olympic Marathon. Atmosphere 9:192.
https://doi.org/10.3390/atmos9050192
    Lemke B, Kjellstrom T (2012) Calculating workplace WBGT from meteorological data: a tool
for climate change assessment. Ind Health 50:267–278. https://doi.org/10.2486/indhealth.MS1352
    Liljegren JC, Carhart RA, Lawday P, Tschopp S, Sharp R (2008) Modeling the wet bulb
globe temperature using standard meteorological measurements. J Occup Environ Hyg 5:645–655.
https://doi.org/10.1080/15459620802310770
    Lindberg F, Grimmond CSB (2011) The influence of vegetation and building morphology on
shadow patterns and mean radiant temperatures in urban areas: model development and evaluation.
Theor Appl Climatol 105:311–323. https://doi.org/10.1007/s00704-010-0382-8
    Lindberg F, Grimmond CSB, Gabey A, Huang B, Kent CW, Sun T, Theeuwes NE, Järvi
L, Ward HC, Capel-Timms I, Chang Y, Jonsson P, Krave N, Liu D, Meyer D, Olofson KFG,
Tan J, Wästberg D, Xue L, Zhang Z (2018) Urban Multi-scale Environmental Predictor
(UMEP): an integrated tool for city-based climate services. Environ Model Softw 99:70–87.
https://doi.org/10.1016/j.envsoft.2017.09.020
    Lindberg F, Holmer B, Thorsson S (2008) SOLWEIG 1.0 – modelling spatial variations of
3D radiant fluxes and mean radiant temperature in complex urban settings. Int J Biometeorol
52:697–713. https://doi.org/10.1007/s00484-008-0162-7
    Lindberg F, Onomura S, Grimmond CSB (2016) Influence of ground surface character-
istics on the mean radiant temperature in urban areas. Int J Biometeorol 60:1439–1452.
https://doi.org/10.1007/s00484-016-1135-x
    Middel A, Krayenhoff ES (2019) Micrometeorological determinants of pedestrian thermal expo-
sure during record-breaking heat in Tempe, Arizona: introducing the MaRTy observational platform.

                                               17
Sci Total Environ 687:137–151. https://doi.org/10.1016/j.scitotenv.2019.06.085
    Pryor JL, Pryor RR, Grundstein A, Casa DJ (2017) The heat strain of various athletic surfaces: a
comparison between observed and modeled wet-bulb globe temperatures. J Athl Train 52:1056–1064.
https://doi.org/10.4085/1062-6050-52.11.15
    Roberts WO (2006) Exertional heat stroke during a cool weather marathon: a case study. Med
Sci Sports Exerc 38:1197–1203. https://doi.org/10.1249/01.mss.0000227302.80783.0f
    Roberts WO (2010) Determining a “do not start” temperature for a marathon on the basis of ad-
verse outcomes. Med Sci Sports Exerc 42:226–232. https://doi.org/10.1249/MSS.0b013e3181b1cdcf
    Roberts WO, Armstrong LE, Sawka MN, Yeargin SW, Heled Y, O’Connor FG (2023) ACSM
expert consensus statement on exertional heat illness: recognition, management, and return to
activity. Curr Sports Med Rep 22:134–149. https://doi.org/10.1249/JSR.0000000000001058
    Romps DM (2026) Wet-bulb temperature from pressure, relative humidity, and air temperature.
J Appl Meteorol Climatol 65:285–298. https://doi.org/10.1175/JAMC-D-25-0130.1
    Schroeder AN, Suriano ZJ, Kliethermes SA, Asplund CA, Roberts WO (2023) Using wet bulb
globe temperature and physiological equivalent temperature as predicative models of medical stress
in a marathon: analysis of 30 years of data from the Twin Cities Marathon. Clin J Sport Med
33:45–51. https://doi.org/10.1097/JSM.0000000000001079
    Sengupta M, Habte A, Xie Y, Lopez A, Buster G (2018b) National Solar Radiation Database
(NSRDB) [dataset]. DOE Open Energy Data Initiative (OEDI), National Renewable Energy
Laboratory. https://doi.org/10.25984/1810289
    Sengupta M, Xie Y, Lopez A, Habte A, Maclaurin G, Shelby J (2018a) The National Solar Radia-
tion Data Base (NSRDB). Renew Sustain Energy Rev 89:51–60. https://doi.org/10.1016/j.rser.2018.03.003
    Shonk JKP, Blunn LP, Kumar V, Wurtz J, Masson V (2026) UCanWBGT: urban street
canyon heat stress calculation for weather and climate models. Q J R Meteorol Soc 152:e70082.
https://doi.org/10.1002/qj.70082
    Suriano ZJ, Durkee J, Quire M, Chiampas G (2026) Spatial variations in wet-bulb globe
temperature during the Bank of America Chicago Marathon. Int J Biometeorol 70:292.
https://doi.org/10.1007/s00484-026-03361-8
    Thorsson S, Rayner D, Palm G, Lindberg F, Carlström E, Börjesson M, Nilson F, Khorram-
Manesh A, Holmer B (2021) Is physiological equivalent temperature (PET) a superior screening
tool for heat stress risk than wet-bulb globe temperature (WBGT) index? Eight years of data from
the Gothenburg half marathon. Br J Sports Med 55:825–830. https://doi.org/10.1136/bjsports-
2019-100632
    U.S. Geological Survey (2019) USGS Lidar Point Cloud IL 4-County Cook 2017, 3D Elevation
Program. Registry of Open Data on AWS, https://registry.opendata.aws/usgs-lidar/ (accessed 6
December 2026)
    Vanos JK, Kosaka E, Iida A, Yokohari M, Middel A, Scott-Fleming I, Brown RD (2019) Planning
for spectator thermal comfort and health in the face of extreme heat: the Tokyo 2020 Olympic
marathons. Sci Total Environ 657:904–917. https://doi.org/10.1016/j.scitotenv.2018.11.447
    Vihma T (2010) Effects of weather on the performance of marathon runners. Int J Biometeorol
54:297–306. https://doi.org/10.1007/s00484-009-0280-x
    Warren RA (2025) A consistent treatment of mixed-phase saturation for atmospheric thermody-
namics. Q J R Meteorol Soc 151:e4866. https://doi.org/10.1002/qj.4866
    Yaglou CP, Minard D (1957) Control of heat casualties at military training centers. AMA Arch
Ind Health 16:302–316. PMID: 13457450
    Zippenfenig P (2024) Open-Meteo.com Weather API, version 1.4.0 [software]. Zenodo.
https://doi.org/10.5281/zenodo.14582479



                                               18
   Zonato A, Kamath HG, Sudharsan N, Monaco L, Kittner J, Wolf L, Demuzere M, Middel
A, Bechtel B, Milelli M (2026) GLIDE-SOL: a GPU-accelerated global lightweight infrastruc-
ture for diagnostic environmental modeling with SOLWEIG. Geosci Model Dev 19:7389–7413.
https://doi.org/10.5194/gmd-19-7389-2026




                                           19
A      Supplementary material
Table S1. WBGT bias and RMSE by station and race day for SOLWEIG-GPU with ERA5-F and
SEN-F forcing (uncorrected, surveyed tripod cell).

                                        Bias,                   RMSE,
                                        ERA5-F       Bias,      ERA5-F            RMSE,
Station      Race day      Hours        (°C)         SEN-F (°C) (°C)              SEN-F (°C)
AS11         2022-10-09    8            -4.6         -0.3          5.2            0.7
AS11         2023-10-08    6            -1.2         -0.6          1.3            0.7
AS11         2024-10-13    6            -1.5         -1.0          1.7            1.1
AS11         2025-10-12    6            -5.0         -2.5          5.3            2.8
AS11         2026-10-11    6            -6.0         -1.6          6.1            1.7
AS15         2022-10-09    8            -5.4         -1.6          6.0            1.9
AS15         2023-10-08    7            -2.2         -1.2          2.3            1.3
AS15         2024-10-13    7            -2.9         -1.5          3.2            1.8
AS15         2025-10-12    7            -4.4         -2.2          4.7            2.4
AS15         2026-10-11    7            -5.8         -2.0          5.9            2.3
AS18         2022-10-09    9            -5.7         -1.2          6.0            1.5
AS18         2023-10-08    8            -2.1         -1.1          2.3            1.3
AS18         2024-10-13    8            -3.1         -1.6          3.4            2.0
AS18         2025-10-12    9            -5.6         -2.4          5.9            2.6
AS18         2026-10-11    8            -5.5         -2.2          5.6            2.3
AS5          2022-10-09    5            -4.9         -1.5          5.5            1.5
AS5          2023-10-08    4            -2.3         -1.2          2.5            1.2
AS5          2024-10-13    4            -3.4         -2.6          3.7            2.8
AS5          2025-10-12    5            -4.5         -1.3          4.6            2.3
AS5          2026-10-11    4            -5.7         -1.5          5.8            1.6
FC           2022-10-09    10           -4.2         -1.2          4.7            2.0
FC           2023-10-08    10           -0.7         -0.4          1.9            1.6
FC           2024-10-13    9            -2.3         -1.3          2.7            1.6
FC           2025-10-12    9            -4.7         -2.6          4.8            2.7
FC           2026-10-11    8            -4.5         -2.0          4.7            2.0

    Table S2. SOLWEIG-GPU configurations and point-model baselines including LIL-MDW
(Liljegren model with Midway Airport METAR), on the 142 station-hours where all inputs exist
(Midway lacks the 2025 race morning; airport times are UTC and were shifted to local time).

Model (142
station-hours
with Midway
data; no 2025)     Bias (°C)         MAE (°C)           RMSE (°C)          r
SOLWEIG-GPU        -3.67             3.73               4.34               0.90
(ERA5-F)
SOLWEIG-GPU        -1.33             1.48               1.73               0.98
(SEN-F)



                                               20
Model (142
station-hours
with Midway
data; no 2025)    Bias (°C)           MAE (°C)           RMSE (°C)              r
SOLWEIG-GPU       -0.98               1.30               1.62                   0.97
(SEN-F) + TA
SOLWEIG-GPU       -0.16               1.04               1.42                   0.96
(SEN-F,
corrected)
LIL-SEN           +1.24               1.67               2.05                   0.96
LIL-MDW           -0.31               1.47               2.20                   0.92
LIL-ERA5          -0.73               1.71               2.46                   0.90

   Table S3. Block-bootstrap 95% intervals by race day and by station.

                                                         Bias (°C) [95%         RMSE (°C) [95%
Scope             Model               Hours              interval]              interval]
2022-10-09        SOLWEIG-GPU         40                 -4.96 [-5.49, -4.46]   5.46 [4.98, 5.91]
                  (ERA5-F)
2022-10-09        SOLWEIG-GPU         40                 -1.14 [-1.48, -0.69]   1.63 [1.21, 1.91]
                  (SEN-F)
2022-10-09        SOLWEIG-GPU         40                +0.71 [+0.42,           1.86 [1.60, 2.24]
                  (SEN-F,                               +1.05]
                  corrected)
2022-10-09        LIL-SEN             40                +2.25 [+1.77,           2.89 [2.50, 3.08]
                                                        +2.49]
2022-10-09        LIL-ERA5            40                -2.02 [-2.39, -1.62]    3.67 [3.42, 4.00]
2023-10-08        SOLWEIG-GPU         35                -1.59 [-2.19, -1.01]    2.07 [1.73, 2.37]
                  (ERA5-F)
2023-10-08        SOLWEIG-GPU         35                 -0.83 [-1.16, -0.52]   1.33 [1.03, 1.54]
                  (SEN-F)
2023-10-08        SOLWEIG-GPU         35                -0.14 [-0.41,           1.02 [0.51, 1.41]
                  (SEN-F,                               +0.10]
                  corrected)
2023-10-08        LIL-SEN             35                +0.86 [+0.60,           1.47 [1.07, 1.76]
                                                        +1.07]
2023-10-08        LIL-ERA5            35                +1.20 [+0.69,           1.94 [1.41, 2.38]
                                                        +1.63]
2024-10-13        SOLWEIG-GPU         34                -2.60 [-3.10, -2.01]    2.98 [2.35, 3.45]
                  (ERA5-F)
2024-10-13        SOLWEIG-GPU         34                 -1.51 [-1.92, -1.23]   1.85 [1.48, 2.29]
                  (SEN-F)
2024-10-13        SOLWEIG-GPU         34                 -1.27 [-1.69, -0.96]   1.69 [1.23, 2.18]
                  (SEN-F,
                  corrected)



                                              21
                                        Bias (°C) [95%         RMSE (°C) [95%
Scope        Model         Hours        interval]              interval]
2024-10-13   LIL-SEN       34           -0.21 [-0.92,          1.30 [0.88, 1.75]
                                        +0.20]
2024-10-13   LIL-ERA5      34           -0.89 [-1.59, -0.29]   1.84 [1.35, 2.30]
2025-10-12   SOLWEIG-GPU   36           -4.87 [-5.29, -4.50]   5.11 [4.69, 5.56]
             (ERA5-F)
2025-10-12   SOLWEIG-GPU   36           -2.29 [-2.53, -1.88]   2.59 [2.43, 2.72]
             (SEN-F)
2025-10-12   SOLWEIG-GPU   36           -0.75 [-0.96, -0.30]   1.59 [1.34, 1.92]
             (SEN-F,
             corrected)
2025-10-12   LIL-SEN       36           +0.63 [+0.48,          1.48 [0.83, 2.22]
                                        +0.80]
2025-10-12   LIL-ERA5      36           -1.21 [-1.64, -0.74]   1.63 [1.19, 2.06]
2026-10-11   SOLWEIG-GPU   33           -5.42 [-5.86, -4.91]   5.58 [5.09, 5.99]
             (ERA5-F)
2026-10-11   SOLWEIG-GPU   33           -1.91 [-2.08, -1.67]   2.06 [1.80, 2.24]
             (SEN-F)
2026-10-11   SOLWEIG-GPU   33           -0.10 [-0.31,          0.67 [0.56, 0.79]
             (SEN-F,                    +0.19]
             corrected)
2026-10-11   LIL-SEN       33           +1.89 [+1.65,          1.99 [1.77, 2.20]
                                        +2.14]
2026-10-11   LIL-ERA5      33           -1.06 [-1.58, -0.54]   1.46 [1.19, 1.77]
AS11         SOLWEIG-GPU   32           -3.73 [-5.29, -2.08]   4.44 [2.75, 5.58]
             (ERA5-F)
AS11         SOLWEIG-GPU   32           -1.17 [-1.94, -0.55]   1.58 [0.83, 2.25]
             (SEN-F)
AS11         SOLWEIG-GPU   32           +0.00 [-0.73,          1.53 [0.72, 2.19]
             (SEN-F,                    +0.75]
             corrected)
AS11         LIL-SEN       32           +1.39 [+0.62,          1.96 [0.93, 2.69]
                                        +2.07]
AS11         LIL-ERA5      32           -0.70 [-1.78,          2.49 [1.42, 3.51]
                                        +0.72]
AS15         SOLWEIG-GPU   36           -4.16 [-5.37, -2.89]   4.71 [3.29, 5.74]
             (ERA5-F)
AS15         SOLWEIG-GPU   36           -1.71 [-2.05, -1.41]   1.99 [1.61, 2.30]
             (SEN-F)
AS15         SOLWEIG-GPU   36           -0.33 [-0.80,          1.25 [0.84, 1.54]
             (SEN-F,                    +0.14]
             corrected)
AS15         LIL-SEN       36           +1.28 [+0.47,          1.90 [1.08, 2.54]
                                        +2.07]
AS15         LIL-ERA5      36           -0.71 [-1.57,          2.13 [1.20, 3.10]
                                        +0.31]


                                   22
                                                           Bias (°C) [95%         RMSE (°C) [95%
Scope             Model             Hours                  interval]              interval]
AS18              SOLWEIG-GPU       42                     -4.44 [-5.59, -3.06]   4.91 [3.59, 5.85]
                  (ERA5-F)
AS18              SOLWEIG-GPU       42                     -1.70 [-2.16, -1.24]   1.99 [1.54, 2.38]
                  (SEN-F)
AS18              SOLWEIG-GPU       42                    -0.43 [-1.03,           1.42 [0.93, 1.77]
                  (SEN-F,                                 +0.28]
                  corrected)
AS18              LIL-SEN           42                    +1.00 [+0.21,           1.95 [1.31, 2.62]
                                                          +1.83]
AS18              LIL-ERA5          42                    -1.29 [-2.08, -0.19]    2.36 [1.70, 2.97]
AS5               SOLWEIG-GPU       22                    -4.21 [-5.09, -3.13]    4.63 [3.54, 5.43]
                  (ERA5-F)
AS5               SOLWEIG-GPU       22                     -1.59 [-2.07, -1.29]   1.98 [1.46, 2.46]
                  (SEN-F)
AS5               SOLWEIG-GPU       22                    -0.23 [-1.36,           1.80 [0.96, 2.41]
                  (SEN-F,                                 +0.51]
                  corrected)
AS5               LIL-SEN           22                    +0.49 [-0.76,           2.07 [1.47, 2.56]
                                                          +1.35]
AS5               LIL-ERA5          22                    -1.51 [-2.31, -0.59]    2.51 [1.40, 3.45]
FC                SOLWEIG-GPU       46                    -3.23 [-4.49, -1.73]    3.90 [2.79, 4.72]
                  (ERA5-F)
FC                SOLWEIG-GPU       46                     -1.43 [-2.09, -0.80]   2.03 [1.68, 2.42]
                  (SEN-F)
FC                SOLWEIG-GPU       46                    -0.33 [-0.86,           1.41 [1.07, 1.65]
                  (SEN-F,                                 +0.19]
                  corrected)
FC                LIL-SEN           46                    +1.20 [+0.49,           1.92 [1.15, 2.51]
                                                          +1.90]
FC                LIL-ERA5          46                    -0.26 [-1.10,           2.18 [1.25, 2.86]
                                                          +0.82]

    Table S4. ACSM risk category assigned by each method, by observed category (counts of
station-hours; no hour reached very high).

                                                                  SOLWEIG-
                              SOLWEIG-      SOLWEIG-              GPU (SEN-F,
                              GPU           GPU                   corrected):
                              (ERA5-F): low (SEN-F): low          low /              LIL-SEN: low
Observed                      / moderate /  / moderate /          moderate /         / moderate /
category       Hours          high          high                  high               high
Low            114            114 / 0 / 0        114 / 0 / 0      107 / 7 / 0        103 / 11 / 0
Moderate       49             49 / 0 / 0         32 / 17 / 0      14 / 34 / 1        3 / 36 / 10
High           15             6/9/0              0 / 13 / 2       0 / 2 / 13         0 / 0 / 15


                                            23
  Table S5. Sensitivity of high-risk detection to the threshold (applied to observed and modelled
WBGT alike), 178 station-hours; all high-risk hours fall on race day 2026.

                                                         SEN-F,
High-risk     Observed      ERA5-F:        SEN-F: hits   corrected:     LIL-SEN:       LIL-ERA5:
threshold     high-risk     hits / false   / false       hits / false   hits / false   hits / false
(°C)          hours         alarms         alarms        alarms         alarms         alarms
22.5          16            0/0            2/0           16 / 2         16 / 12        13 / 0
23.0          15            0/0            2/0           13 / 1         15 / 10        12 / 1
23.5          9             0/0            1/0           8/3            9 / 13         6/3
24.0          8             0/0            0/0           5/2            8 / 12         6/3




                                               24
Figure S1. Hourly observed and modelled WBGT at every station and race day: observations (black),
SOLWEIG-GPU (SEN-F) (grey), SOLWEIG-GPU (SEN-F, corrected) (blue) and LIL-SEN (green). Model
values at the surveyed tripod positions.




                                               25
