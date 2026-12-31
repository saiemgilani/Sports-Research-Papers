<!-- source: library/preprints/arXiv/2026/2026 - Pre- and Post-Exercise Monitoring of Physiological Skin States in Sportsmen Using 77 GHz FMCW Radar and Wavelet Scattering Transform - Kotte et al.pdf -->
<!-- item: https://arxiv.org/abs/2609.23158 -->
<!-- authors: Vijith Varma Kotte; Muhammad Mahboob Ur Rahman; Sajid Ahmed; Tareq Y. Al-Naffouri -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-31; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Pre- and Post-Exercise Monitoring of Physiological Skin States in Sportsmen Using 77 GHz FMCW Radar and Wavelet Scattering Transform

                                                                                                                                                                                          1




                                            Pre- and Post-Exercise Monitoring of Physiological
                                             Skin States in Sportsmen Using 77 GHz FMCW
                                                 Radar and Wavelet Scattering Transform
                                                    Vijith Varma Kotte, Member, IEEE, Muhammad Mahboob Ur Rahman, Senior Member, IEEE, Sajid
                                                                 Ahmed, Senior Member, IEEE, and Tareq Y. Al-Naffouri, Fellow, IEEE
                                              Abstract—This paper presents a contactless radar sensing                  reasons. It enables non-invasive hydration monitoring, early
                                           framework that classifies physiologically-induced changes in the             detection of heat stress or exhaustion, personalized recovery
                                           superficial skin layer following intense fixed-duration physical             guidance, objective workout intensity estimation, longitudinal
                                           activity along with water intake restriction. A 77 GHz frequency-
                                                                                                                        skin health tracking, and seamless integration with smart
arXiv:2609.23158v1 [eess.SP] 19 Sep 2026




                                           modulated continuous wave (FMCW) radar is used to capture
                                           high-resolution range profiles from the subject’s chest, seated in           IoT environments for automated interventions (e.g., cooling,
                                           front of the radar, before and after sports activity. Since the              hydration alerts) [1], [2]. However, traditional assessment
                                           electromagnetic penetration into biological tissue is inherently             methods rely on invasive biomarkers or wearable sensors that
                                           shallow at millimeter-wave frequencies, the sensing is confined              require skin contact, frequent calibration, and active user com-
                                           primarily to the stratum corneum and upper epidermis. We
                                           demonstrate that exercise-induced thermoregulation, perspira-                pliance, limiting scalability in smart healthcare and athletic
                                           tion residue deposition, and transient shifts in superficial tissue          training settings [3], [4].
                                           hydration produce measurable alterations in quasi-static radar                  Millimeter-wave radar, particularly at 77 GHz, offers a
                                           reflectivity. We utilize single-chirp snapshots of duration 102.4            natural IoT-based solution for contactless skin state mea-
                                           µs in order to suppress confounders such as slow-varying car-                surement. At this frequency, the propagation in biological
                                           diopulmonary motion, followed by lightweight feature extraction
                                           via the Wavelet Scattering Transform (WST) and classification                tissue is strongly attenuated due to high dielectric losses [5].
                                           using light-weight machine learning models suitable for edge                 This physical property confines the radar sensing interaction
                                           nodes. Leave-one-subject-out cross-validation on a dataset of                primarily to the skin-air interface, stratum corneum, and
                                           15 sportsmen measured pre- and post-exercise yields a mean                   upper epidermis—which are all influenced by the exercise-
                                           classification accuracy of 91.55% with a 95% confidence interval             induced physiological changes [6]. Thus, 77 GHz IoT radar is
                                           of [84.27, 98.83]%. Interpretability analysis reveals that low-
                                           order scattering coefficients (capturing overall signal energy and           inherently sensitive to variations in permittivity and reflectivity
                                           amplitude stability) dominate discriminative power, consistent               of superficial skin layers caused by sweat residue, hydration
                                           with quasi-static changes in skin surface permittivity. The results          shifts, and thermoregulation. Further, when deployed at the
                                           establish a proof-of-concept for radar-based, edge deployable                edge, the IoT radar can perform local inference, transmit only
                                           classification of post-exercise skin states, opening new avenues             lightweight latent data for split computing, and operate without
                                           for non-contact physiological monitoring in sports science.
                                                                                                                        body-worn devices, preserving user comfort and privacy.
                                              Index Terms—FMCW radar, 77 GHz, non-contact sensing,                         Prior RF-IoT-based physiological monitoring solutions have
                                           post-exercise skin physiological state, wavelet scattering trans-            mainly focused on vital-sign extraction or hydration-level
                                           form, machine learning, edge intelligence.
                                                                                                                        classification. Continuous-wave and Doppler radars have been
                                                                    I. I NTRODUCTION                                    used to estimate respiration and heart rates using phase or
                                                                                                                        micro-Doppler modulation over multiple slow-time samples
                                              Intense physical exercise combined with water intake re-
                                                                                                                        [7]. Other RF-IoT solutions include non-contact hydration
                                           striction is a common experimental paradigm used to assess
                                                                                                                        classification using WiFi, software-defined radio, and radar
                                           the physiological well-being, endurance, and recovery capacity
                                                                                                                        measurements [8], [9]. Contact-based IoT solutions such as
                                           of athletes and sportsmen under thermal and hydration stress
                                                                                                                        electrodermal and dielectric sensing have also shown that
                                           [1]. Such conditions induce significant systemic stress, which,
                                                                                                                        external stressors such as sweat alters physiological response
                                           among other changes, triggers measurable changes in the phys-
                                                                                                                        of the skin (e.g., change in hydration level) [2], [10], [11].
                                           iological state of the superficial skin. These changes include
                                                                                                                        However, when it comes to mmWave IoT radar, claims such
                                           vasodilation, hyperthermia, eccrine sweat secretion, perspira-
                                                                                                                        as dehydration monitoring require careful interpretation due
                                           tion residue deposition, and dynamic shifts in stratum corneum
                                                                                                                        to the shallow penetration depth of mmWave frequencies and
                                           water content [1]. Consequently, the skin—particularly the
                                                                                                                        cardiopulmonary motion, that can confound measurements.
                                           skin-air interface and upper epidermal layers—undergoes al-
                                                                                                                        Thus, we are of opinion that, a lightweight, interpretable
                                           terations in its dielectric and morphological properties.
                                                                                                                        classification of skin states—rather than exact hydration es-
                                              Measuring the exercise-induced skin state changes via in-                 timation—is a physically and theoretically sound approach.
                                           ternet of things (IoT) devices is important due to a number of                  Motivated by these considerations, the contributions of this
                                             The authors are with the Department of Electrical and Computer Engineer-   work are: (i) a 77 GHz FMCW IoT radar dataset from 15
                                           ing, CEMSE Division, King Abdullah University of Science and Technology      athletes under pre-activity and fluid-restricted post-activity
                                           (KAUST), Thuwal 23955, Saudi Arabia. Corresponding author: Muhammad          conditions; (ii) an edge-deployable inference pipeline using
                                           Mahboob Ur Rahman (email: muhammad.rahman@kaust.edu.sa). This re-
                                           search was supported by funding from KAUST Center of Excellence for Smart    single-chirp sampling (102.4 µs) to suppress cardiopulmonary
                                           Health (KCSH), under award number 5932.                                      signatures, combined with wavelet scattering transform fea-

                                                                                                                                              2



tures and lightweight machine learning; and (iii) a leave-
one-subject-out validation achieving 91.55% mean accuracy,
demonstrating that post-exercise superficial radar-response
changes are discriminative for subject-independent skin state
classification.

 II. I OT R ADAR - BASED S KIN S ENSING : C HALLENGES &
                       S OLUTIONS
Challenge 1: Ambient Skin Sensing in IoT Environments. IoT-
enabled health monitoring in smart gyms, athletic training
facilities, and remote healthcare settings is traditionally done
by means of wearable sensors impose adherence burdens, skin         Fig. 1. Experimental setup: contact-less physiological skin-state monitoring
irritation, and frequent maintenance, limiting scalability.         using 77 GHz FMCW radar.
   Solution: Millimeter-wave IoT radar could offer viable
insights into contactless skin physiological sensing, thanks        IoT edge devices, while ensuring that classification decisions
to the physics guiding the radio frequency signal interaction       are driven by genuine skin-state changes rather than artifacts
with the human tissue. For the 77 GHz IoT radar used in             due to periodic cardiopulmonary motion.
this work, the wavelength is 3.9 mm, which implies that the
propagation in biological tissue is strongly attenuated due
                                                                     III. E XPERIMENTAL P ROTOCOL AND DATA ACQUISITION
to high dielectric losses. Consequently, the radar response is
dominated by the skin–air interface and superficial epidermal       A. Configuration of IoT Radar System
region (stratum corneum and upper epidermis) rather than               Data were acquired using an INRAS 77 GHz FMCW
deeper tissues [5], [12]. This physical constraint guides the       MIMO radarbook operating with a 2 GHz bandwidth, two
radar IoT-based skin state monitoring, as it isolates surface-      transmit (Tx), and sixteen receive (Rx) antennas. The radar
level physiological changes without interference from deep          IoT system was configured using a single Tx–Rx channel with
tissue and fat layers.                                              a standoff distance of 1 m from the subject’s chest. The radar
Challenge 2: Capturing Exercise-Induced Changes in Su-              emitted linear chirps with a duration of 102.4 µs and 256 fast-
perficial Skin Layers. Intense physical activity in the heat,       time samples per chirp. This configuration provides a range
combined with fluid restriction triggers multiple surface-level     resolution of approximately 7.5 cm, sufficient to separate the
responses—thermoregulatory vasodilation, elevated skin tem-         subject’s chest response from background clutter. Fig. 1 shows
perature, eccrine sweat secretion, perspiration residue deposi-     the experimental setup.
tion, and shifts in stratum corneum water content. The radar
IoT sensor must be sensitive enough to detect these subtle          B. Data Collection Protocol and Data Labeling Strategy
dielectric modulations reliably.
                                                                       Fifteen university-level ultimate frisbee athletes participated
   Solution: The physiological stressors (i.e., heat, exercise,
                                                                    in the study under IRB approval (KAUST IBEC Protocol
water intake restriction) alter the local complex permittivity
                                                                    24IBEC032). Written informed consent was obtained from all
ϵ∗ and surface conductivity of the skin-air interface. For a
                                                                    participants. The experimental protocol followed a controlled
simplified√normal-incidence
                       √     model, the reflection coefficient is
                                                                    pre/post-exercise design:
Γ ≈ (1 − ϵ∗ )/(1 + ϵ∗ ), so changes in ϵ∗ directly modulate
the amplitude and phase of radar returns [2], [10], [11].              • Pre-Activity Reference State: Radar recordings were done

Thus, 77 GHz radar is sensitive enough to transduce exercise-             after subjects rested for 15 minutes in a hot outdoor
induced skin state variations into measurable baseband signal             environment, providing the pre-exercise reference skin
perturbations, enabling reliable differentiation between pre-             state.
and post-exercise physiological skin states.                           • Post-Exercise State: Subjects engaged in 2 hours of

Challenge 3: Suppressing Cardiopulmonary Confounders. A                   intense sports activity without water intake. Post-exercise
major challenge for radar-based physiological IoT sensing is              radar recordings were collected within 10 minutes after
distinguishing intended skin-state changes from periodic vital-           cessation.
sign artifacts (respiration at 0.1–0.5 Hz, cardiac activity at      Each recording session lasted 1–2 minutes. For each subject
0.8–2.5 Hz). Traditional approaches require slow-time sam-          and condition, 125 single-chirp samples are selected for anal-
pling and complex filtering, increasing computational load on       ysis, yielding 1875 samples per class and 3750 samples in
resource-constrained edge nodes.                                    total. Labels were assigned as pre-activity and post-exercise
   Solution: Our framework samples single FMCW chirps               superficial skin states. For each selected sample, one chirp
of duration T = 102.4 µs, several orders of magnitude               and one receive channel corresponding to the dominant chest
shorter than cardiopulmonary cycles. This design explicitly         response were used to form a 1 × 256 fast-time vector.
suppresses explicit slow-time vital-sign signatures, emphasiz-      The same selection procedure was applied uniformly across
ing instantaneous amplitude, phase, and spectral variations of      subjects and sessions. No multi-chirp averaging was used,
the radar response. The result is a compact, low-complexity         preserving the single-chirp quasi-static representation adopted
representation suitable for lightweight machine learning on         in this study.

                                                                                                                                                       3



                        IV. M ETHODOLOGY
   The acquired single-chirp radar samples are processed
through the following pipeline: FMCW range profiling, chest-
response selection, WST feature extraction, and machine-
learning classification.

A. Signal Model
   The basic system model of the proposed system is de-
picted in Fig. 1. The FMCW chirp signal transmitted from
transmitting antenna in complex form can be expressed as:
                 Bt
s(t) = ej2π(fc + 2T )t , where T is chirp duration, fc is carrier
frequency, B is bandwidth of the transmitted signal, t is fast-
time index (0 < t < T ). The transmitted signal gets reflected
                                                                                 Fig. 2. Classification accuracy across NB, SVM, KNN, Kernel, and NN
from the targets and is picked up by the receive antennas.                       methods for different WST quality factors (Q = [2, 1], [4, 1], [8, 1]).
Considering L targets in the field-of-view of radar, the received
signal becomes:                                                                  C. Wavelet Scattering Transform (WST) for Feature Extraction
                       L                                                            The WST is a deep convolutional network with fixed,
                               α̃l ej2π(fc + 2T )(t−τl ) + n̄(t)
                       X                            Bt
            r(t) =                                                         (1)   mathematically designed filters that extract low-variance,
                       l=1                                                       translation-invariant features from time-series data [13]. It
where α̃l and Rl are the attenuation factor and distance of lth                  cascades wavelet modulus operations with low-pass filter-
target, respectively. τl = 2R                                                    ing, producing a hierarchical representation robust to small
                            c is the round trip delay of the lth
                              l


target, c is the speed. The term n̄(t) ∼ N (0, σ 2 ) is noise. The               temporal shifts and amplitude scaling. We employ Gabor
received signal in (1) is multiplied by the transmitted chirp                    (analytic Morlet) wavelets with quality factor Q controlling
signal and then passed it through a low-pass filter, known as                    the frequency resolution.
demodulation. The demodulated received signal becomes                            D. Machine Learning Classification
                      L                                                             Extracted features are fed into five classifiers: Naive Bayes
                              α̃l ej2πfc τl ej2π( 2T )t + n(t),
                      X                                  Bτ
           x(t) =                                                          (2)   (NB), Support Vector Machine (SVM), K-Nearest Neighbors
                       l=1                                                       (KNN), Kernel-based method, and a Feedforward Neural
                                          Bt                                     Network (NN). Model selection prioritizes computational ef-
where n(t) = n̄∗ (t)ej2π(fc + 2T )t . Substituting τl in (2), the
                                                                                 ficiency for potential edge deployment. Validation employs 5-
demodulated received signal can be written as
                                                                                 fold cross-validation and Leave-One-Subject-Out cross-testing
                L                   
                                        2BRl
                                                                                to evaluate generalization across inter-subject variability.
                              j2π               t
                X
       x(t) =          αl e              cT
                                                    + n(t),       0≤t≤T    (3)                     V. R ESULTS AND A NALYSIS
                l=1
                                                                                  For the proposed single-chirp analysis, one chirp and one
                     4πfc Rl                                   2BRl
                 j                                   j2π               t         receive channel corresponding to the dominant chest reflection
where αl = α̃l e        . The term e
                        c                          in (3) is com-
                                                                cT


plex sinusoidal signal which contains the range information                      are selected, yielding a 1 × 256 fast-time vector per sample.
of the targets. The beat frequencies, fbl = 2BR                                  The resulting vectors are processed using a wavelet scattering
                                                     cT , can be
                                                        l


estimated by performing a Fast Fourier Transform (FFT) to                        transform with analytic Morlet wavelets. The invariance scale
the received signal in (3) across the fast-time, i.e., range FFT.                is set to 128 samples, corresponding to half of the signal
In this work, the range profile is used to identify the dominant                 length. The WST output is arranged as a tensor of size
chest reflection, while the corresponding single-chirp radar                     25 × 8 × 3750, where 25 denotes the number of scattering
vector is used for WST-based feature extraction.                                 paths, 8 denotes the number of temporal scattering windows,
                                                                                 and 3750 denotes the total number of radar samples. For
B. Pre-Processing Stage                                                          classifier input, this tensor is reshaped into a 3750×200 feature
                                                                                 matrix by concatenating the scattering-path and temporal-
  Each selected single-chirp vector is first windowed using a
                                                                                 window dimensions. Eventually a number of ML classifiers
Hamming window to reduce range sidelobes:
                                                                                 are evaluated using the extracted WST features.
                          xw (t) = x(t) · w(t)                             (4)      Fig. 2 compares the classification performance obtained
                                                                                 without WST and with WST features using different quality
An FFT is then applied across the fast-time dimension to                         factors, namely Q = [2, 1], Q = [4, 1], and Q = [8, 1]. Across
obtain the range profile. A second-order-section (SOS) Butter-                   classifiers, Q = [4, 1] provides the best tradeoff between
worth band-pass filter is used to retain the range interval con-                 feature compactness and discriminative resolution. The WST
taining the dominant chest reflection and suppress background                    features consistently outperform the raw-signal baseline, indi-
clutter and multipath components. The resulting 1 × 256 radar                    cating that the scattering representation captures stable multi-
vector is passed to the WST feature-extraction stage.                            scale structure in the radar response. The adopted reshaping

                                                                                                                                                                  4



strategy, denoted WST Q41, also outperforms the alternative                       supporting subject-independent classification. The compact
unfolding strategy WST0 Q41, suggesting that preserving the                       single-chirp input and low-dimensional WST representation
joint scattering-path and temporal-window structure improves                      make the pipeline suitable for edge-AI-enabled IoT health
class separability.                                                               monitoring. The key advantage of proposed method lies in
   To evaluate subject-independent generalization and avoid                       the IoT radar’s ability to perform local, real-time classification
subject-level data leakage, leave-one-subject-out (LOSO)                          without body-worn devices, enabling seamless integration into
cross-validation is used as the primary validation protocol.                      smart healthcare IoT ecosystems such as intelligent gyms,
Random 5-fold cross-validation (CV) is repeated over 10 runs                      remote athlete monitoring systems, and ambient-assisted living
only as a secondary reference. As summarized in Table I, the                      environments.
LOSO accuracies are lower than the random CV results, as                             Future work will aim to design a multi-modal IoT skin
expected under a stricter subject-independent setting. Never-                     sensing system by collecting concurrent ground-truth mea-
theless, the NN classifier achieves the highest mean LOSO                         surements of skin temperature, corneometry, sweat electrolyte
accuracy of 91.55% with a 95% confidence interval (CI)                            concentration, and body-mass loss. Implementing the entire
of [84.27, 98.83]%, demonstrating that the proposed radar-                        pipeline on a low-power IoT edge platform (e.g., ARM Cortex-
WST pipeline can discriminate pre-activity and post-exercise                      M based microcontroller with an integrated radar front-end)
superficial skin states across unseen subjects.                                   and evaluate its energy consumption, inference latency, and
   To interpret the discriminative WST features, two-sample                       robustness across diverse environmental conditions is another
t-statistics are computed across the 200 WST coefficients.                        possible direction for future work.
This analysis is used only as an exploratory feature-ranking                                                R EFERENCES
tool, since multiple chirps from the same subject are not fully                    [1] J. D. Périard, T. M. Eijsvogels, and H. A. Daanen, “Exercise under
independent. As shown in Fig. 3, the dominant features are                             heat stress: thermoregulation, hydration, performance implications, and
concentrated in low-order scattering coefficients. Specifically,                       mitigation strategies,” Physiological reviews, 2021.
                                                                                   [2] S. Liaqat, K. Dashtipour, A. Rizwan, M. Usman, S. A. Shah, K. Arshad,
the zeroth-order coefficients contribute approximately 67.9%                           K. Assaleh, and N. Ramzan, “Personalized wearable electrodermal
of the total mean absolute t-statistic, followed by second-                            sensing-based human skin hydration level detection for sports, health
order (24.4%) and first-order (7.6%) coefficients. Since zeroth-                       and wellbeing,” Scientific Reports, vol. 12, no. 1, p. 3715, 2022.
                                                                                   [3] S. Siyoucef, R. Al-Aslani, M. Adnane, M. M. U. Rahman, T.-M.
order coefficients mainly describe low-pass signal energy and                          Laleg-Kirati, and T. Y. Al-Naffouri, “Internet of medical things for
amplitude stability, their dominance is consistent with quasi-                         non-invasive and non-contact dehydration monitoring away from the
static changes in the radar reflection from the superficial skin                       hospital: state-of-the-art, challenges and prospects,” IEEE Transactions
                                                                                       on Instrumentation and Measurement, 2025.
interface after exercise.                                                          [4] H. F. Posada-Quintero, N. Reljin, A. Moutran, D. Georgopalis, E. C.-H.
                                                                                       Lee, G. E. Giersch, D. J. Casa, and K. H. Chon, “Mild dehydration
                            TABLE I                                                    identification using machine learning to assess autonomic responses to
M EAN CLASSIFICATION ACCURACIES ALONG WITH STANDARD DEVIATION                          cognitive stress,” Nutrients, vol. 12, no. 1, p. 42, 2019.
(SD) OF VARIOUS CLASSIFIERS USING 10- RUN CV AND LOSO TESTING .                    [5] C. Gabriel, S. Gabriel, and E. Corthout, “The dielectric properties of
                                                                                       biological tissues: I. literature survey,” Phys. Med. Biol., vol. 41, no. 11,
  Classifier   CV Test Accu. ±       LOSO Test Accu.        95%          CI            pp. 2231–2249, 1996.
               SD (10 runs)          ± SD (%)               (LOSO)                 [6] Y. T. Kelman, S. Asraf, N. Ozana, N. Shabairou, and Z. Zalevsky,
  NB           89.84 ± 1.52          76.35 ± 15.98          [68.26, 84.43]             “Optical tissue probing: human skin hydration detection by speckle
  SVM          92.16 ± 1.12          80.32 ± 15.85          [72.30, 88.34]             patterns analysis,” Biomed. Opt. Express, vol. 10, no. 9, pp. 4874–4883,
  KNN          90.29 ± 0.87          77.87 ± 14.55          [70.50, 85.23]             2019.
  Kernel       96.51 ± 1.11          85.07 ± 13.90          [78.03, 92.10]         [7] V. V. Kotte, S. Ahmed, M. Alouini, and T. Y. Al-Naffouri, “Joint esti-
  NN           99.28 ± 0.56          91.55 ± 14.39          [84.27, 98.83]             mation of single target’s high amplitude difference doppler frequencies
                                                                                       in fmcw radar,” IEEE Trans. on Radar Sys., no. 2, pp. 112–124, 2024.
                                                                                   [8] H. M. Buttar, K. Pervez, M. M. U. Rahman, A. N. Mian, K. Riaz, and
                                                                                       Q. H. Abbasi, “Noncontact monitoring of dehydration using RF data
                                                                                       collected off the chest and the hand,” IEEE Sensors journal, vol. 24,
                                                                                       no. 3, pp. 3574–3582, 2023.
                                                                                   [9] J. M. Sosa, V. V. Kotte, S. Ahmed, M. M. U. Rahman, M.-S. Alouini,
                                                                                       and T. Y. Al-Naffouri, “From radio waves to wellness: Radar and
                                                                                       machine learning for noncontact dehydration assessment,” IEEE Journal
                                                                                       of Electromagnetics, RF and Microwaves in Medicine and Biology, 2026.
                                                                                  [10] Y. Choi, S. J. Oh, and J. H. Lee, “Novel technology at hand to measure
                                                                                       skin hydration by biodisplay smartphone touch screen panel,” Sci. Rep.,
                                                                                       vol. 11, no. 1, p. 19410, 2021.
                                                                                  [11] Y. Zhang et al., “Contactless galvanic skin response sensing using
                                                                                       millimeter-wave radar,” IEEE Trans. Biomed. Circuits Syst., vol. 16,
Fig. 3. (a) Top 20 discriminative WST coefficients ranked by |t|-statistic. (b)        no. 5, pp. 892–901, 2022.
Relative contribution by scattering order: S0 dominates, capturing low-pass       [12] K. R. Foster and M. A. Stuchly, “Electromagnetic interaction with skin
energy variations consistent with quasi-static surface reflectivity shifts.            at millimeter wave frequencies,” IEEE Trans. Biomed. Eng., vol. 49,
                                                                                       no. 4, pp. 376–382, 2002.
                           VI. C ONCLUSION                                        [13] S. Mallat and S. Zhifei, “Group invariant scattering,” Commun. Pure
                                                                                       Appl. Math., vol. 65, no. 10, pp. 1331–1398, 2012.
   This study demonstrated an IoT-based contactless 77 GHz
FMCW radar framework for classifying pre- and post-exercise
superficial skin states across 15 athletes. The integration of
single-chirp radar sensing, WST-based feature extraction, and
lightweight ML classifiers achieves 91.55% LOSO accuracy,
