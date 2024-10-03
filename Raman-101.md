- [Raman Spectroscopy](#raman-spectroscopy)
  - [0. Spectroscopy](#0-spectroscopy)
  - [1. What is Raman Spectroscopy](#1-what-is-raman-spectroscopy)
    - [1.1 Raman Scattering](#11-raman-scattering)
    - [1.2 Raman Shift](#12-raman-shift)
    - [1.3 Vibration modes](#13-vibration-modes)
    - [1.4 Fluorescence](#14-fluorescence)
    - [1.5 Laser power vs Laser wavelength](#15-laser-power-vs-laser-wavelength)
  - [2. Spectral Resolution](#2-spectral-resolution)
    - [2.1 Slit](#21-slit)
    - [2.2 Diffraction Gratings](#22-diffraction-gratings)
    - [2.3 Spectrometer focal length](#23-spectrometer-focal-length)
    - [2.4 Detectors](#24-detectors)
    - [2.5 Excitation Laser](#25-excitation-laser)
  - [3. Surface Enhanceed Raman Scattering (SERS)](#3-surface-enhanceed-raman-scattering-sers)
  - [4. Confocal Raman Microscope](#4-confocal-raman-microscope)
    - [4.1 Objective Lens and Lateral Spatial Resolution](#41-objective-lens-and-lateral-spatial-resolution)
  - [5. Determining Focal Length](#5-determining-focal-length)
  - [6. Preparation of Liquid and Solid Samples](#6-preparation-of-liquid-and-solid-samples)



# Raman Spectroscopy 

In this 101 page, I compiled the knowledge that required to understand Raman experiment.

Every subsection will have a reference link so you can read the article youself.

## 0. Spectroscopy
[link](https://en.wikipedia.org/wiki/Spectroscopy)

`Spectroscopy` is  a field of study that measures spectra, specifically, electromagnetic spectra.
If you can not imagine what the hell is this, remember that visible light is an electromagnetic wave that range from 400 - 700 nm.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/c/cf/EM_Spectrum_Properties_edit.svg/1280px-EM_Spectrum_Properties_edit.svg.png)

> By <a href="//commons.wikimedia.org/wiki/User:Inductiveload" title="User:Inductiveload">Inductiveload</a>, <a rel="nofollow" class="external text" href="http://mynasadata.larc.nasa.gov/images/EM_Spectrum3-new.jpg">NASA</a> - self-made, information by NASABased off of <a href="//commons.wikimedia.org/wiki/File:EM_Spectrum3-new.jpg" title="File:EM Spectrum3-new.jpg">File:EM Spectrum3-new.jpg</a>&nbsp;by <a href="https://en.wikipedia.org/wiki/NASA" class="extiw" title="w:NASA">NASA</a>The butterfly icon is from the P icon set, <a href="//commons.wikimedia.org/wiki/File:P_biology.svg" title="File:P biology.svg">File:P biology.svg</a>The humans are from the Pioneer plaque, <a href="//commons.wikimedia.org/wiki/File:Human.svg" title="File:Human.svg">File:Human.svg</a>The buildings are the Petronas towers and the Empire State Buildings, both from <a href="//commons.wikimedia.org/wiki/File:Skyscrapercompare.svg" title="File:Skyscrapercompare.svg">File:Skyscrapercompare.svg</a>, <a href="http://creativecommons.org/licenses/by-sa/3.0/" title="Creative Commons Attribution-Share Alike 3.0">CC BY-SA 3.0</a>, <a href="https://commons.wikimedia.org/w/index.php?curid=2974242">Link</a>

So, in this field, we do some measurement on an object and see a graph where x-axis is wavelength and y-axis is intensity.

![alt text](image/spectra-1.png)

Single measurement results in 1 line of graph.

## 1. What is Raman Spectroscopy

### 1.1 Raman Scattering
[link](https://en.wikipedia.org/wiki/Raman_scattering)

`Scattering` is the phenomenon when we shine an incident light (photon) to an object, the object absorbs the photon energy and eventually release the energy back in a form of photon. 

There are two types of `scattering`. (1) is [Rayleigh Scattering](https://en.wikipedia.org/wiki/Rayleigh_scattering) or `elastic scattering`  where the scattered photons have the same energy as the incident one but different direction. The intensity is usually in a range of 0.1% to 0.01% relative to the incident photons. 

> Photon energy has this equation
> $$ E = hf $$
> Where 
> - $E$ is energy
> - $h$ is Plank constant
> - $f$ is frequency which is $f = \frac{c}{\lambda}$ where $c$ is the spped of light and $\lambda$ is the wavelength 
> 
> [link](https://en.wikipedia.org/wiki/Photon_energy)

(2) is `Raman Scattering` or `inelastic scattering` is even smaller fraction of the scattered photons. The scattered photon has different energy (stokes if scattered energy is lower and anti-stokes if energy is higher).

![image](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f9/Ramanscattering.svg/1920px-Ramanscattering.svg.png)

> CC BY-SA 3.0, https://commons.wikimedia.org/w/index.php?curid=2772554

![image](https://www.edinst.com/wp-content/uploads/2020/03/Raman-Scattering-1-1024x625.png)

> https://www.edinst.com/blog/what-is-raman-spectroscopy/

The name `Raman` is a contribution to the Indian physicist, [C. V. Raman](https://en.wikipedia.org/wiki/C._V._Raman)

> Quantum mechanically `Stokes` and `Anti-Stokes` are equally likely processes. 
> 
> However, with an ensemble of molecules, the majority of molecules will be in the ground vibrational level (`Boltzmann distribution`) and `Stokes scatter` is the statistically **more probable process**. As a result, the `Stokes Raman scatter` is **always more intense** than the `anti-Stokes` and for this reason, it is nearly always the `Stokes Raman scatter` that is measured in `Raman spectroscopy`.
> 
> [link](https://www.edinst.com/blog/what-is-raman-spectroscopy/)

### 1.2 Raman Shift

From above, you see that the scattering wavelength is relative to the incident light. Thus, we analyze the scattering in the term of *shift from the incident* with the equation below.

$$ \Delta \hat{v} (cm^{-1}) = ( \frac{1}{\lambda_{0}(nm)} - \frac{1}{\lambda_{1}(nm)} ) \times \frac{(10^7 nm)}{cm} $$

where
- $\Delta\hat{v}$ is called *wavenumber* with a unit of $cm^{-1}$
- $\lambda_0$ is the wavelength of the incident light and
- $\lambda_1$ is the wavelength of the Raman scatter.

### 1.3 Vibration modes
[link](https://en.wikipedia.org/wiki/Molecular_vibration)

The scattered light is casued from the molecule vibration. 
There are 6 ways of vibration.

It is important to know that Raman can not detect every vibration modes.
You will need to know whether the measured substance is `Raman Active` or not.

### 1.4 Fluorescence

`Fluorescence` is the term uses for describing the high background noise in the Raman spectrum.

![image](https://www.edinst.com/wp-content/uploads/2020/03/Raman-Shift-768x493.png)

The line in green has fluorescence which cover most of the peaks on the Raman scatter.

Fluorescence can be caused by the sample, the substrate, or the optical elements of the objective len.

One way to avoid this noise is to choose the laser wavelength with the longer wavelength (toward Near-Infrared) produce fewer fluorescence.

### 1.5 Laser power vs Laser wavelength

The intensity of Raman scattering is propotional to $\lambda^{-4}$.
Thus, the longer wavelength (toward Near-Infrared), lower the Raman scatter.

Raman Intensity varies following the (1) Acquisition/Exposure time and (2) Laser Power. If you want to obtain the same intensity with longer wavelength laser, you have to increase either the Acquisition/Exposure time or Laser Power. However, doing so will also incrase the risk of damanging the sample.


## 2. Spectral Resolution

[link](https://www.edinst.com/blog/spectral-resolution-in-raman-spectroscopy/)

There are five factors that causes the resolution of measured spectrum. slit size, diffraction grating, spectrometer focal length, detector, and the excitation laser.

For this section, I only summarized the article for the sake of reference. It is recommended that you read the original [link](https://www.edinst.com/blog/spectral-resolution-in-raman-spectroscopy/).

### 2.1 Slit

Slit effects the resolution and intensity.

| Slit    | Resolution (sharpness) | Intensity |
|---------|------------------------|-----------|
| smaller | higher                 | lower     |
| bigger  | lower                  | higher    |


### 2.2 Diffraction Gratings

Grating is the number of smaller gap defined as groove/millimetre (g/mm)

Our Horiba instrument has two gratings. 600 g/mm and 1800 g/mm.

The grating is used to disperses the signal onto the detector.
With higher number of groove, we get a higher resolution but we will obtain smaller bandwidth.

In addition, the theoretical wavelength limit ($\lambda$) with *N* grooves is $\frac{2}{N}$.

| Grating (groove/mm) | Intensity | Resolution | Bandwidth | Upper Limit |
|---------------------|-----------|------------|-----------|-------------|
| 600                 | higher    | lower      | bigger    | < ~833 nm   |
| 1800                | lower     | higher     | smaller   | < ~556 nm   |

More about Grating can be read from [here](https://www.edinst.com/technical-note-grating-selection-for-raman-spectroscopy/)

### 2.3 Spectrometer focal length

I don't know the focal length of our Horiba instrument.

![image](https://www.edinst.com/wp-content/uploads/2020/07/Image-3-768x569.png)



### 2.4 Detectors

> Detector choice is concerned more with excitation laser source and detector speed and the detector is not chosen for its enhancement of spectral resolution. Simply, detectors used in Raman spectroscopy have varying pixel size, and the **smaller the pixel size** the **higher the spectral resolution**.

### 2.5 Excitation Laser

> The **spectral resolution decreases** as the **excitation wavelength decreases** since Raman spectra uses an energy related unit (wavenumber, cm-1)

## 3. Surface Enhanceed Raman Scattering (SERS)

[link](https://www.edinst.com/blog/surfaced-enhanced-raman-scattering-sers/)

There will be time you encounter this term.
Eseentailly, it is a way to increase the intensity of Raman Scattering by placing the analyte (object you want to measure) on the SERS substrate.

However, we need to becareful with what SERS substrate we chose. If your analyte required this acquisition technique, you better study this more.

## 4. Confocal Raman Microscope

[link](https://www.edinst.com/blog/what-is-confocal-raman-microscopy/)

![image](https://www.edinst.com/wp-content/uploads/2020/06/Confocal-Raman-Microscope-Image-1-768x732.png)

Our Horiba instrument is this.

The interesting is the objective lens.

### 4.1 Objective Lens and Lateral Spatial Resolution

The Objective lens is a microscope len that will both use for focusing the laser beam on the analyte and obtaing the scattering signal. When we selecting a len, we consider (1) Magnification power (5x, 10x, 100x), (2) Numerical Aperture (NA). With this and excitation wavelength, we can calculate the `Lateral Spatial Resolution` as follow

$$ \texttt{Lateral Spatial Resolution} = \frac{0.61\lambda}{\texttt{NA}}$$

In our collection, we have three lens.
Below is the table calculating the Lateral Spatial Resolution when using 785 nm excitation laser.

| No | Magnification Power | Numerical Aperture (NA) | Lateral Spatial Resolution |
|----|---------------------|-------------------------|----------------------------|
| 1  |  5X                 | Unknown                 | biggest number of all      |
| 2  | 10X                 | 0.30                    | 1596 nm                    |
| 3  | 50X                 | 0.50                    | 958  nm                    |

The word `lateral` here means the planar X-Y in 3D.
It is mostly the ability to block out-of-focus Raman scatter which result in cloudy singals.
It is well explained [here](https://www.edinst.com/blog/pinhole-confocal-microscope/)

## 5. Determining Focal Length
[link](https://www.researchgate.net/post/How_do_I_get_to_know_the_focal_length_of_an_objective_lens_from_the_known_magnification_and_numerical_aperture#:~:text=If%20this%20is%20a%20microscope,pupil%20at%20the%20observer's%20iris.)

> **James A Carter III**
> 
> If this is a microscope objective working at finite conjugates, then the **focal length can be computed from the standard tube length.** The conventional microscope will create a real image in the tube that the eyepiece will image to (or near) infinity with the exit pupil at the observer's iris. The standard tube length is generally 160mm but some vendors use values as large as 210mm.

> **Stephen Eckhardt**
>
> I confirm James Carter's answer. If you have a DIN microscope objective (160mm tube length, not infinity corrected), then the focal length is given by the following:
> 
> flange - object distance = 45 mm
> 
> flange - image distance = 150 mm
> 
> total track = 150 + 45 = 195 mm
> 
> effective object distance (s) = 195 / (m + 1), where m = magnification
> 
> effective focal length = m * s / (m + 1)
> 
> For a 45X objective, this works out to
> 
> However, if the objective is infinity corrected, as James says, the focal length depends on the focal length of the tube lens for which it was designed. If the objective has an M25 thread, it was designed for Leica or Nikon, and the tube lens focal length(TLFL) is 200mm. If the thread is RMS (0.8" x 36 TPI), it could be Olympus (TLFL = 180mm) or Zeiss (TLFL = 165mm). Other tube lens focal lengths are possible. Given the TLFL, the objective focal length is:
> 
> FL = TLFL / m
> 
> HTH

## 6. Preparation of Liquid and Solid Samples
*Brian M. Cullum and Tuan Vo-Dinh*

> Ref [link](https://application.wiley-vch.de/books/sample/3527321500_c01.pdf)

In summary, there step to consider when you want to meaure liquid/solution sample.
But it seems that this is irrelevant to our blood sample.