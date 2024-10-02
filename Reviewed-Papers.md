- [2020 | Quantitative analysis of human blood serum using vibrational spectroscopy](#2020--quantitative-analysis-of-human-blood-serum-using-vibrational-spectroscopy)
  - [Equipments](#equipments)
  - [Samples](#samples)
  - [Preprocessing](#preprocessing)
  - [Analysis](#analysis)
  - [Measurement](#measurement)
  - [Reference Signal](#reference-signal)
  - [Result](#result)
  - [Discussion](#discussion)


# 2020 | Quantitative analysis of human blood serum using vibrational spectroscopy

![](https://cellgs.e2ecdn.co.uk/Pages/serum-vs-plasma.jpg)

> What is `Serum`? Read [here](https://www.cellgs.com/blog/serum-vs-plasma-do-you-know-the-difference.html)


Instead of directly measuring the spectra from the blood samples, the author uses the serum extracted from the blood.

What we learn from this paper are the following.

1. How to measure the aqueous analyte
2. Glucose is a `lower molecular weight fraction`
3. In clinical process, blood preparation is usually done (Serum vs Plasma)

## Equipments

| Item          | Name                          |
|---------------|-------------------------------|
| Raman         | Horiba Jobin-Yvon LamRam HR800 |
| Type          | Confocal                      |
| Microscope    | Olympus IX71 inverted microscope |
| Temperature   | 18 C                          |
| Len           | Olympus LUMPlanF1 (X60 water immersion) |
| Spatial Resolution    | ~1-2 $\mu$m           |
| Laser Intensity   | 35-49 mW                  |
| Laser source      | 532 or 785 nm             |
| Confocal Hole     | 100 $\mu$m                |
| Grating           | 300 lines/mm              |
| Spectral Dispersion (785) | ~1.5 $cm^{-1}$    |
| Spectral Dispersion (532) | ~1.0 $cm^{-1}$    |
| Detector      | 16-but Peltire cooled CCD     |
| Measurement   | $2 \times 30 s$ or $3 \times 80 s$ |
| Spectral Range    | 400 - 1800 $cm^{-1}$      |

## Samples

| Item | Name |
|------|------|
| Serum | [Lab](#serum-detail) |
| Glucose | D-glucose (Fisher scientific, UK) |

> **Lab** <a name="serum-detail"></a>
>
> Sterile filtered human serum from normal mixed pool (off the clot) was (1) purchased from TCS Biosciences (Ireland), or Sigma Aldrich (Ireland) (2) was donated by the University Hospital (CHU) Bretonneau de Tours (France), as part of the Cancéropôle du Grand-Ouest consortium.

Range of glucose concentration

| Range          | Meaning        |
|----------------|----------------|
| < 60 mg/dL     | hypo-glycemia  |
| 70 - 110 mg/dL | normal         |
| > 120 mg/dL    | hyper-glycemia |

> **Some note**
> 
> **0 - 220 mg/dL**: F. Bonnier, H. Blasco, C. Wasselet, G. Brachet, R. Respaud, L.F.C.S. Carvalho, D. Bertrand, M.J. Baker, H.J. Byrne, I. Chourpa, Ultra-filtration of human serum for improved quantitative analysis of low molecular weight biomarkers using ATR-IR spectroscopy, Analyst 142 (2017) 1285–1298, doi:http://dx.doi.org/10.1039/c6an01888b.
> 
> **440 mg/dL**    :  D.R. Parachalil, C. Bruno, F. Bonnier, H. Blasco, I. Chourpa, M.J. Baker, J. McIntyre, H.J. Byrne, Analysis of bodily fluids using vibrational spectroscopy: a direct comparison of Raman scattering and infrared absorption techniques for the case of glucose in blood serum, Analyst 144 (2019) 3334–3346, doi:http://dx.doi.org/10.1039/c9an00125e.


## Preprocessing

1. Smoothing with Savitzky-Golay (polynomial order of 5 and window 13)
2. Baseline correction with rubberband
3. Extended Multiplicative Signal Correction (EMSC) 
    - Remove spectral interferents and underline water spectrum.
    - $x = w_rs_r-w_ns_n-w_bs_b$ where $x$ is the measured signal, $s_r$ is reference signal, $s_n$ is interferent, $s_b$ is baseline polynomial. EMSC will fit the $w_r$, $w_n$, and $w_b$.
    - 

## Analysis

> The principle methodology for quantitative analysis was the of Partial Least Squares Regression (PLSR).
> PLSR is a multivariate statistical method which aims to establish a model that relates the variations of the spectral data to a series of relevant targets, in this case analyte concentrations, or clinical parameters. 
> The PLSR model attempts to elucidate factors which account for the systematic majority of variation in predictors $X$ (spectral data) versus associated responses $Y$ (target values of analyte concentration) [^45]

[^45]: H.J. Byrne, P. Knief, M.E. Keating, F. Bonnier, Spectral pre and post processing for infrared and Raman spectroscopy of biological tissues and cells, Chem. Soc. Rev. 45 (2016) 1865–1878, doi:http://dx.doi.org/10.1039/c5cs00440c.

1. Train PLSR model using cross validation.
2. Cross Validation with random split 50:50 train:test.
3. Root Mean Square Error over n-CV for metric.
4. $R^2$ is used for correlation between predicted concentration and spectral intensity.
5. number of latent variables in PLSR is optimised with the lowest RMSE.

## Measurement

![image](image/backscatter-180.png)

> Raman spectroscopy is potentially more amenable to the quantitative measurement of analytes in aqueous solutions, as the water bands are relatively weaker, in comparison to IR.
> The ability to measure biomolecules in their native environment eradicates (completely destroy) potentially detrimental (tending to casue harm) effects of aggregation on the spectral profile, the need for spatial averaging over the area of a dried deposit (spot with no water?), and problems with saturation in optically thick samples.

> **Measurement** can be performed by **focussing the Raman source laser into the fluid** (rather than onto the surface) and **long focal depths sample increased number of analyte molecules**, although there is a **trade-off with the collection efficiency of the object**, which **decreases with numerical aperture**, in the backscattering geometry.

> ### Backscattering Geometry
>
> >Quantitative laser Raman spectroscopy on colored substances is considered, and it is shown that sample positioning and concentration are less critical when 180° illumination is used in place of the more common 90° illumination. 
> >In addition, the correction of Raman intensities for sample absorption is easily accomplished for data collected via backscattering (180° geometry), and the appropriate equations are presented. 
> >A spinning sample cell and holder are described for 180° illumination. 
> >The design utilizes simple and inexpensive sample tubes which are conveniently employed with standard liquids and solids as well as volatile, air-sensitive, and corrosive compounds. 
> >Provision for sample heating and cooling is described.
> >
> >Ref: [link](https://journals.sagepub.com/doi/abs/10.1366/000370274774332371?journalCode=aspc)
>
> In short, positioning and concentration are not critical when 180° illumination is used.
> ### Note
>
> AIT instrument is 0° backscattering. 
> The 180° backscattering is not deployed in Thailand and the cost of buying this module is over millions.

> The use of glass precludes the use of a 785 nm laser [^68][^69], and thus a 532 nm laser was chosen as the source This set-up also has the added advantage of providing high quality, consistent Raman spectra from a sample volumes as low as 1 $\mu$L.

[^68]: L.T. Kerr, H.J. Byrne, B.M. Hennelly, Optimal choice of sample substrate and laser wavelength for Raman spectroscopic analysis of biological specimen, Anal. Methods 7 (2015) 5041–5052, doi:http://dx.doi.org/10.1039/c5ay00327j.
[^69]: L.M. Fullwood, D. Griffiths, K. Ashton, T. Dawson, R.W. Lea, C. Davis, F. Bonnier, H.J. Byrne, M.J. Baker, Effect of substrate choice and tissue type on tissue preparation for spectral histopathology by Raman microspectroscopy, Analyst 139 (2014) 446–454, doi:http://dx.doi.org/10.1039/c3an01832f.

## Reference Signal

![image](image/reference-glucose.png)

Raman spectra of the pure serum, $\gamma$ globulin (>100 mg/mL), albumin (>100 mg/mL), glucose (>450 mg/mL) and urea (>100 mg/mL), $\beta$-carotene (>100 mg/mL) prepared with minimal amount of water were used as reference spectra for EMSC.

## Result

![image](image/result-glucose.png)

> Although excellent PLSR models were achievable for aqueous solutions of glucose, over the extended concentration range of 0 1000 mg/dL, in the analysis of glucose content of the spiked human serum, interference of urea features in the PLSR analysis was clearly evident, and a satisfactory PLSR model for glucose was only achievable for the reduced spectral range of 1030 $\textnormal{cm}^{-1}$ to 1400 $\textnormal{cm}^{-1}$.

**Table 2**
Summary of the results obtained from the patient samples [^34].

| Analyte | Analysis range | Concentration range (mg/dL) | $\textnormal{R}^{2}$ RMSECV (mg/dL) | Standard deviation (mg/dL) |
|---------|----------------|-----------------------------|-------------------|----------------------------|
|Total protein (whole serum)      | 400 - 1800 $\textnormal{cm}^{-1}$ | 4200 - 7900 | 0.82 | 115 | 5.7 |
| $\gamma$ globulin (whole serum) | 1150 - 1600 $\textnormal{cm}^{-1}$ | 329 - 1404 | 0.88 | 126 | 4.6
| Albumin (HMWF)                  | 400 - 1800 $\textnormal{cm}^{-1}$ | 2600 - 4780 | 0.90 | 90 | 1.2
| Glucose (LMWF)                  | 1030 - 1400 $\textnormal{cm}^{-1}$ | 52.5 - 434.2 | 0.84 | 1.8 | 3.5
| Urea (LMWF)                     | 400 - 1800 $\textnormal{cm}^{-1}$ | 2.52 - 78.99 | 0.92 | 1.7 | 2.9
| Urea (LMWF)                     | 800 - 1030 $\textnormal{cm}^{-1}$ | 2.52 - 78.99 | 0.97 | 1.1 | 2.5

[^34]: F. Bonnier, G. Brachet, R. Duong, T. Sojinrin, R. Respaud, N. Aubrey, M.J. Baker, H.J. Byrne, I. Chourpa, Screening the low molecular weight fraction of human serum using ATR-IR spectroscopy, J. Biophotonics 9 (2016) 1085–1097, doi:http://dx.doi.org/10.1002/jbio.201600015.


## Discussion

Bonnier et al. undertook a systematic study of different microscope geometries, concluding that an inverted geometry, using a X60 water immersion objective to focus a 785 nm laser source through the underside of a $\textnormal{CaF}_2$ substrate gave the best performance [^33].
A water droplet between the objective and substrate provided improved optical coupling of the source laser to the sample, and the backscattered Raman signal. 
The laser focus in the liquid sample is beyond the plane of the substrate, and the limited focal depth means that sample volumes as low as 1 $\mu$L can be measured.

[^33]: F. Bonnier, F. Petitjean, M.J. Baker, H.J. Byrne, Improved protocols for vibrational spectroscopic analysis of body fluids, J. Biophotonics 7 (2014) 167–179, doi:http://dx.doi.org/10.1002/jbio.201300130.


Parachalil et al. demonstrated that the $\textnormal{CaF}_2$ substrate could be replaced by a commercial, glass coverslip (0.16-0.19 mm) bottomed vesicle (Lab-tek plate), more amenable to clinical translation, albeit using a 532 nm as source [^28], to avoid the intrinsic fluorescence of glass at 785 nm [^68][^69].

[^28]: D.R. Parachalil, B. Brankin, J. McIntyre, H.J. Byrne, Raman spectroscopic analysis of high molecular weight proteins in solution-considerations for sample analysis and data pre-processing, Analyst 143 (2018) 5987–5998, doi:http://dx.doi.org/10.1039/c8an01701h.

A similar set up was employed by Medipally et al. [^102], who used either 532 nm or 785 nm for analysis of blood plasma in a coverslip bottomed 96 well plate, suggesting that fluorescence from the glass is not an issue, under these conditions. 
They also demonstrated automated analysis of multiple samples, and therefore the potential for a higher throughout technique.

[^102]: D.K.R.R. Medipally, A. Maguire, J. Bryant, J. Armstrong, M. Dunne, M. Finn, F. M. Lyng, A.D. Meade, Development of a high throughput (HT) Raman spectroscopy method for rapid screening of liquid blood plasma from prostate cancer patients, Analyst 142 (2017) 1216–1226, doi:http://dx.doi.org/10.1039/c6an02100j.

Proximity of the laser source to the absorption resonance of an analyte can, however, be a double edged sword. 
Without considering any potential photochemical effects, strong absorption of an analyte present in high concentrations can result in a depletion of the laser intensity before it comes to a focus, and a reduced Raman signal, which can also be reabsorbed by the analyte, resulting in a loss of the (quantitative) linear relationship between the measured Raman signal and the analyte [^111].
Excited chromophores can also re-emit light as fluorescence or phosphorescence, which can add significantly to the Raman background, at times swamping the signal. 
For wavelengths above ~500 nm, no such chromophores exist amongst the endogenous constituents of human serum, and no strong fluorescence is observable.

[^111]: D.R. Parachalil, Screening of Human serum/plasma Using Vibrational Spectroscopy for Early Disease Diagnostics and Therapeutic Drug Monitoring, Technological University Dublin, 2019.

Surface enhanced Raman spectroscopy is often cited as a route towards significantly improved quantitative analysis of low molecular weight analytes. 
Bonifacio et al. have examined in detail the applications of colloidal SERS to analysis of human plasma and serum, and have concluded that, due to adsorption on the surface, preventing the formation of hotspots, intense and repeatable spectra are obtained only if proteins are filtered out from samples [^118].

[^118]: A. Bonifacio, S. Dalla Marta, R. Spizzo, S. Cervo, A. Steffan, A. Colombatti, V. Sergo, Surface-enhanced Raman spectroscopy of blood plasma and serum using Ag and Au nanoparticles: a systematic study, Anal. Bioanal. Chem. 406 (2014) 2355–2365, doi:http://dx.doi.org/10.1007/s00216-014-7622-1.

Nevertheless, the technique may be appropriate for highly sensitive detection and quantification of small blood borne molecules, and its potential role in TDM (Therapeutic drug monitoring) was reviewed in 2016 [^39].

[^39]: A. Jaworska, S. Fornasaro, V. Sergo, A. Bonifacio, Potential of surface enhanced raman spectroscopy (SERS) in therapeutic drug monitoring (TDM). A critical review, Biosensors 6 (2016) E17, doi:http://dx.doi.org/10.3390/bios6030047.

[^37]: D.R. Parachalil, C. Bruno, F. Bonnier, H. Blasco, I. Chourpa, J. McIntyre, H.J. Byrne, Raman spectroscopic screening of high and low molecular weight fractions of human serum, Analyst 144 (2019) 4295–4311, doi:http://dx.doi.org/10.1039/c9an00599d.