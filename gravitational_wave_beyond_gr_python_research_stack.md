# Gravitational-Wave Waveform Modeling & Beyond-GR Python Stack

A curated reference guide to the production-grade Python packages used in gravitational-wave (GW) waveform modeling, black hole spectroscopy, and Bayesian tests of General Relativity (GR) for LIGO–Virgo–KAGRA (LVK), LISA, and Cosmic Explorer.

---

## Quick-Reference Summary

| Research Stage | Package | Primary Role in Beyond-GR Research |
| :--- | :--- | :--- |
| **1. Inspiral & Core Infrastructure** | `LALSuite` (`lalsimulation`) | Standard LVK waveform library, detector noise PSDs, and ppE/PN baselines |
| **1. Inspiral & Core Infrastructure** | `PyCBC` | Matched filtering, waveform mismatch ($\mathcal{M}$), and time/frequency-domain signal processing |
| **2. Strong-Field Dynamics (EOB)** | `pySEOBNR` | Modular Python/Cython Effective-One-Body (EOB) framework (`SEOBNRv5` family) for injecting modified fluxes & QNMs |
| **2. Strong-Field Dynamics (EOB)** | `TEOBResumS` | Alternative state-of-the-art EOB model supporting eccentric, tidal, and beyond-GR extensions |
| **2. Strong-Field Dynamics (Self-Force)** | `FEW` (`fastemriwaveforms`) | GPU/CPU Extreme Mass-Ratio Inspiral (EMRI) waveforms for LISA beyond-GR tests |
| **3. Merger, Ringdown & NR** | `qnm` | High-precision Kerr quasinormal mode (QNM) frequencies and spherical-spheroidal mixing coefficients |
| **3. Merger, Ringdown & NR** | `ringdown` | Time-domain Bayesian black hole spectroscopy (overtones, QNM frequency/damping deviations) |
| **3. Merger, Ringdown & NR** | `sxs` | Python interface to the Simulating eXtreme Spacetimes (SXS) Numerical Relativity catalog |
| **4. Bayesian Inference & Testing GR** | `bilby` | Standard LVK Bayesian parameter estimation and model-comparison (Bayes factor) framework |
| **4. Bayesian Inference & Testing GR** | `dynesty` | Dynamic nested sampling backend used with `bilby` for computing Bayesian evidence $\mathcal{Z}$ |
| **4. Bayesian Inference & Testing GR** | `dingo` | Neural Posterior Estimation (Simulation-Based Inference) for rapid GW parameter estimation |

---

## Environment Setup Best Practices

Because several GW packages rely on compiled C/Cython/CUDA extensions (e.g., `lalsuite`, `pyseobnr`, `few`, `torch`), it is strongly recommended to use **`conda` / `mamba`** and separate environments for standard LVK/EOB work versus GPU-accelerated EMRI/SBI work.

```bash
# 1. Core LVK + EOB + Bayesian Inference environment
conda create -n gw-eob python=3.10
conda activate gw-eob
conda install -c conda-forge lalsuite pycbc bilby dynesty

# 2. Separate GPU environment for FEW / Dingo (recommended)
conda create -n gw-gpu python=3.10
conda activate gw-gpu
```

---

## Stage 1: Linearized GR, Inspiral & Core Signal Processing

### 1. `LALSuite` (`lalsimulation`)
* **Repository / Docs:** [git.ligo.org/lscsoft/lalsuite](https://git.ligo.org/lscsoft/lalsuite)
* **Install:** `conda install -c conda-forge lalsuite` or `pip install lalsuite`
* **Purpose:** The foundational LIGO Algorithm Library. Provides access to standard inspiral–merger–ringdown (IMR) approximants (`IMRPhenomXPHM`, `SEOBNRv4PHM`, `NRSur7dq4`), analytical detector Power Spectral Densities (PSDs), and time/frequency-domain strain utilities.
* **Beyond-GR Use Case:** Benchmarking new beyond-GR waveforms against standard GR templates and computing parameterized post-Einsteinian (ppE) phase deviations.

### 2. `PyCBC`
* **Repository / Docs:** [github.com/gwastro/pycbc](https://github.com/gwastro/pycbc)
* **Install:** `pip install pycbc`
* **Purpose:** End-to-end Python toolkit for GW signal processing, matched filtering, overlap/mismatch ($\mathcal{M}$) calculations, and accessing open LVK strain data (GWOSC).
* **Beyond-GR Use Case:** Computing waveform faithfulness and mismatch $\mathcal{M}(h_{\text{GR}}, h_{\text{bGR}})$ across detector bands (O4, Cosmic Explorer, Einstein Telescope) to test detectability and parameter degeneracies.

---

## Stage 2: Strong-Field Dynamics (EOB & Self-Force)

### 3. `pySEOBNR`
* **Repository / Docs:** [git.ligo.org/waveforms/software/pyseobnr](https://git.ligo.org/waveforms/software/pyseobnr)
* **Install:** `pip install pyseobnr` (or clone and install in editable mode `pip install -e .` for modifying the Hamiltonian/fluxes)
* **Purpose:** The modern Python/Cython implementation of the `SEOBNRv5` waveform family developed at AEI Potsdam. Much easier to read, modify, and extend than legacy C code in `LALSuite`.
* **Beyond-GR Use Case:** Directly modifying the EOB Hamiltonian potentials, Post-Newtonian/Post-Minkowskian radiation-reaction fluxes, and ringdown QNM attachment to build theory-specific full IMR waveforms (e.g., for ESGB, dCS, or covariant EFTs).

### 4. `TEOBResumS`
* **Repository / Docs:** [bitbucket.org/teobresums/teobresums](https://bitbucket.org/teobresums/teobresums)
* **Install:** Built from source with Python wrapper (`TEOBResumS-DALI` / `TEOBResumS-GIOTTO`).
* **Purpose:** State-of-the-art EOB waveform generator supporting spin-aligned, precessing, eccentric, hyperbolic, and tidally deformed binaries.
* **Beyond-GR Use Case:** Cross-checking beyond-GR EOB modifications against an independent EOB resummation scheme and studying eccentric/tidal beyond-GR signatures.

### 5. `FEW` (Fast EMRI Waveforms — Black Hole Perturbation Toolkit)
* **Repository / Docs:** [github.com/BlackHolePerturbationToolkit/FastEMRIWaveforms](https://github.com/BlackHolePerturbationToolkit/FastEMRIWaveforms)
* **Install:** `pip install fastemriwaveforms` (supports both CPU and CUDA GPU acceleration)
* **Purpose:** Modular, millisecond-fast waveform generator for Extreme Mass-Ratio Inspirals (EMRIs) in the LISA band, built on Black Hole Perturbation Theory and gravitational self-force.
* **Beyond-GR Use Case:** Plugging modified orbital trajectories, beyond-GR energy/angular-momentum fluxes, or environmental (dark matter / accretion) effects into a production LISA waveform pipeline.

---

## Stage 3: Merger, Ringdown & Numerical Relativity Interfaces

### 6. `qnm`
* **Repository / Docs:** [github.com/duetosymmetry/qnm](https://github.com/duetosymmetry/qnm)
* **Install:** `pip install qnm`
* **Purpose:** Computes Kerr black hole quasinormal mode frequencies $\omega_{\ell m n}$, separation constants, and spherical-spheroidal mixing coefficients using Leaver's method.
* **Beyond-GR Use Case:** Providing exact GR reference QNM spectra to parameterize fractional frequency and damping-time deviations ($\delta f_{\ell m n}, \delta \tau_{\ell m n}$) in beyond-GR ringdown models.

### 7. `ringdown`
* **Repository / Docs:** [github.com/maxisi/ringdown](https://github.com/maxisi/ringdown)
* **Install:** `pip install ringdown`
* **Purpose:** Dedicated time-domain Bayesian inference package for black hole ringdown spectroscopy (avoids frequency-domain windowing artifacts near merger).
* **Beyond-GR Use Case:** Performing no-hair theorem tests, measuring overtone amplitudes, and placing bounds on modified-gravity QNM shifts directly on real LVK merger data.

### 8. `sxs`
* **Repository / Docs:** [github.com/sxs-collaboration/sxs](https://github.com/sxs-collaboration/sxs)
* **Install:** `pip install sxs`
* **Purpose:** Official Python package for downloading, reading, and analyzing waveforms, horizons, and metadata from the Simulating eXtreme Spacetimes (SXS) Numerical Relativity catalog.
* **Beyond-GR Use Case:** Calibrating GR baseline accuracy, quantifying waveform systematics, and testing whether beyond-GR models introduce false-positive GR deviations on pure-GR NR injections.

*(Note: For full 3+1D beyond-GR Numerical Relativity simulations, C++ frameworks such as the **Einstein Toolkit** and **GRChombo** are used on HPC clusters rather than pure Python.)*

---

## Stage 4: Bayesian Inference & Testing General Relativity

### 9. `bilby`
* **Repository / Docs:** [git.ligo.org/lscsoft/bilby](https://git.ligo.org/lscsoft/bilby)
* **Install:** `pip install bilby`
* **Purpose:** User-friendly, modular Bayesian inference library widely used by the LVK collaboration for gravitational-wave parameter estimation and model selection.
* **Beyond-GR Use Case:** Wrapping a custom beyond-GR waveform (e.g., from modified `pySEOBNR`) as a `bilby` source model, running injection-recovery campaigns, and computing Bayes factors ($\ln \mathcal{B}^{\text{bGR}}_{\text{GR}}$) or Savage–Dickey density ratios on real GW events.

### 10. `dynesty`
* **Repository / Docs:** [github.com/joshspeagle/dynesty](https://github.com/joshspeagle/dynesty)
* **Install:** `pip install dynesty`
* **Purpose:** Dynamic nested sampling library that serves as the default sampler inside `bilby`.
* **Beyond-GR Use Case:** Accurately estimating both posterior distributions and the marginal likelihood (Bayesian evidence $\mathcal{Z}$) required for rigorous model comparison between GR and modified gravity.

### 11. `dingo` (Deep Inference for Gravitational-wave Observations)
* **Repository / Docs:** [github.com/dingo-gw/dingo](https://github.com/dingo-gw/dingo)
* **Install:** `pip install dingo-gw` (requires PyTorch + GPU for training)
* **Purpose:** Simulation-Based Inference (SBI) / Neural Posterior Estimation framework that produces full GW posteriors in seconds rather than hours/days.
* **Beyond-GR Use Case:** Scaling beyond-GR parameter estimation and hierarchical population tests to hundreds of LVK events or long-duration next-generation (Cosmic Explorer / Einstein Telescope) signals where standard MCMC/nested sampling becomes computationally prohibitive.

---

## Typical End-to-End Beyond-GR Research Workflow

1. **Analytical Derivation:** Derive covariant beyond-GR corrections (inspiral flux, EOB potential, tidal Love number, or QNM shift $\delta\omega_{\ell m n}$).
2. **Waveform Implementation:** Fork `pySEOBNR` (for LVK/CE) or `FEW` (for LISA) and implement the beyond-GR coupling parameter cleanly.
3. **Validation & Mismatch:** Use `PyCBC` and `sxs` to verify that the GR limit reproduces the baseline to machine precision and compute mismatch $\mathcal{M}$ vs. coupling strength.
4. **Bayesian Inference:** Register the waveform in `bilby` + `dynesty`, run synthetic GR and beyond-GR injection-recovery tests, and then analyze real open LVK data from [GWOSC](https://gwosc.org/).