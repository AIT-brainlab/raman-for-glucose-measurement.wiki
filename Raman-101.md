- [Raman Spectroscopy](#raman-spectroscopy)
  - [0. Spectroscopy](#0-spectroscopy)
  - [1. What is Raman Spectroscopy](#1-what-is-raman-spectroscopy)
    - [1.1 Raman Scattering](#11-raman-scattering)
    - [1.2 Raman Shift](#12-raman-shift)
    - [1.3 Vibration modes](#13-vibration-modes)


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