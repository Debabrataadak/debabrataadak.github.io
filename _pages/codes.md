---
layout: single
title: "Codes & Data"
permalink: /codes/
author_profile: true
---

## Codes

### CAMBER: CAMB with evolving rotation
A modified version of CAMB that computes CMB power spectra (TT, EE, BB, TE, EB, TB, unlensed or lensed) in the
presence of cosmic birefringence. The rotation angle can be constant or vary with time, &beta;(z), as when it is
produced by an ultralight axion-like field that evolves during recombination; a built-in solver gives &beta;(z)
for a field of any mass.
[[GitHub](https://github.com/Debabrataadak/CAMBER)] [[Paper](https://arxiv.org/abs/2611.37678)]

### Dust emissivity with Hamiltonian Monte Carlo
A Python code to estimate the 3D spectral properties of dust in the diffuse ISM using Hamiltonian Monte Carlo
sampling. It helps disentangle Galactic dust from the cosmic infrared background (CIB) in CMB-subtracted maps.
The CIB maps and the different N<sub>HI</sub>-cutoff masks are public.
[[GitHub](https://github.com/shabbir137/dust_emissivity)] [[Paper](https://arxiv.org/abs/2310.01062)]

### cMILC: joint dust & synchrotron Q/U separation
A Python pipeline that simultaneously estimates dust and synchrotron Stokes *Q*, *U* maps from multi-frequency
microwave maps. It works at the interface of parametric and blind component separation, combining the moment
expansion of foreground spectral properties with the constrained ILC.
[[GitHub](https://github.com/Debabrataadak/cMILC_dust_synchrotron)]

## Data products

### Dust polarization simulations over the diffuse ISM
Simulated dust polarization maps built from HI 21-cm column-density maps of the cold, unstable and warm neutral
medium together with a phenomenological Galactic magnetic field model.
[[GitHub](https://github.com/Debabrataadak/Dust-polarization)]
[[Paper](https://www.aanda.org/articles/aa/abs/2020/08/aa36124-19/aa36124-19.html)]

### Dust emissivity, CIB residuals and masks
Residual (expected CIB) maps, dust emissivity maps and the masks used in the HMC dust-emissivity analysis.
[[GitHub](https://github.com/shabbir137/dust_emissivity)] [[Paper](https://arxiv.org/abs/2310.01062)]
