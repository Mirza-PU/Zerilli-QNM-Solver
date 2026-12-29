# Zerilli QNM Solver

A unified minimal-gauge hyperboloidal spectral solver for axial (Regge–Wheeler) and polar (Zerilli) perturbations of Schwarzschild black holes, combined with biorthogonal Petermann conditioning analysis and a perturbative residual neural surrogate (`PT1-Res-MLP`).

## Overview

This repository accompanies the manuscript:

> **Non-Normal Conditioning Asymmetry and Perturbative Residual Neural Surrogates for Regge–Wheeler and Zerilli Quasinormal Modes**  
> Mirza Mudassar Hussain, M. Z. Bhatti, and Zeeshan Yousaf  
> Institute of Mathematics, University of the Punjab, Lahore, Pakistan

The codebase discretizes both the Regge–Wheeler and Zerilli wave equations in minimal-gauge hyperboloidal coordinates using Gauss–Lobatto–Chebyshev collocation ($N = 64$), recasting the quasinormal mode (QNM) problem as a regular generalized eigenvalue problem (GEP) without explicit asymptotic boundary matching.

## Key Features

- **Hyperboloidal Spectral Solver (Phase 1):** Computes complex QNM frequencies $M\omega_{\ell n}$ for $\ell \in \{2, 3\}$ and $n \in \{0, 1, 2\}$, validating against Leaver benchmarks to $2.46 \times 10^{-12}$–$5.43 \times 10^{-12}$ at $(2,0)$ and $1.40 \times 10^{-11}$–$1.49 \times 10^{-11}$ at $(3,0)$, with undeformed isospectrality satisfied to $7.88 \times 10^{-12}$ and $3.64 \times 10^{-12}$, respectively.
- **Non-Normal Conditioning Analysis:** Computes left/right biorthogonal eigenvectors and Petermann condition numbers $\kappa_n$, quantifying intrinsic polar–axial asymmetry ($\kappa_{\mathrm{Z}} / \kappa_{\mathrm{RW}} = 1.053$ at $(2,0)$ and $1.250$ at $(2,1)$) and identifying double-precision breakdown at $(2,2)$ ($\kappa_2 \sim 10^{14}$).
- **Deformation Dataset & PT1 Analysis (Phase 2):** Evaluates $240$ in-distribution ($\epsilon \in [-0.02, 0.02]$) and $60$ out-of-distribution ($|\epsilon| \in [0.025, 0.05]$) Gaussian potential deformations across four modes ($1200$ rows total), recording exact QNM shifts, biorthogonal first-order perturbation theory (`PT1`) shifts, isospectrality breaking $\Delta\omega_{\mathrm{iso}} = \omega_{\mathrm{Z}} - \omega_{\mathrm{RW}}$, and $\kappa_n$.
- **Five-Seed Neural Surrogate Ablation (Phase 3):** Benchmarks `PT1-Res-MLP` against `Direct-MLP` and zero-shot `PT1` across seeds `42–46` using PyTorch. On fundamental modes, `PT1-Res-MLP` reduces median in-distribution $\Delta\omega_{\mathrm{iso}}$ MAE to $1.059 \times 10^{-8}$ at $(2,0)$ and $3.275 \times 10^{-9}$ at $(3,0)$—a $101\times$–$170\times$ improvement over `Direct-MLP`.

## Repository Contents

The scripts generate the following data files and figures used in the manuscript:

- **Datasets & Logs**
  - `phase1_modes_validation.csv` — Leaver errors, PDE residuals, and $\kappa_n$ for undeformed modes
  - `phase1_isospectrality_check.csv` — Undeformed Regge–Wheeler vs. Zerilli spectral differences
  - `phase2_qnm_rw_zerilli_dataset.csv` — 1200-row dataset of ID/OOD Gaussian deformations
  - `phase3_ablation_raw.csv` — Five-seed MAE metrics across `Direct-MLP`, `PT1`, and `PT1-Res-MLP`
- **Figures**
  - `fig01_qnm_complex_plane.pdf` to `fig10_ablation_isospectrality.pdf`

## Requirements

- Python 3.x
- NumPy, SciPy, Pandas, Matplotlib
- PyTorch

## Summary of Main Results (Median MAE, 5 Seeds)

| $(\ell, n)$ | Model | ID $\Delta\omega_{\mathrm{iso}}$ | OOD $\Delta\omega_{\mathrm{iso}}$ |
| :--- | :--- | :---: | :---: |
| $(2, 0)$ | `Direct-MLP` | $1.068 \times 10^{-6}$ | $2.224 \times 10^{-5}$ |
| $(2, 0)$ | `PT1` | $1.351 \times 10^{-7}$ | $1.314 \times 10^{-6}$ |
| $(2, 0)$ | `PT1-Res-MLP` | **$1.059 \times 10^{-8}$** | **$1.040 \times 10^{-6}$** |
| $(2, 1)$ | `Direct-MLP` | $2.087 \times 10^{-5}$ | $6.353 \times 10^{-4}$ |
| $(2, 1)$ | `PT1` | $1.505 \times 10^{-5}$ | **$1.710 \times 10^{-4}$** |
| $(2, 1)$ | `PT1-Res-MLP` | **$9.238 \times 10^{-6}$** | $2.281 \times 10^{-4}$ |
| $(3, 0)$ | `Direct-MLP` | $5.550 \times 10^{-7}$ | $7.650 \times 10^{-6}$ |
| $(3, 0)$ | `PT1` | $1.364 \times 10^{-8}$ | $1.357 \times 10^{-7}$ |
| $(3, 0)$ | `PT1-Res-MLP` | **$3.275 \times 10^{-9}$** | **$1.307 \times 10^{-7}$** |
| $(3, 1)$ | `Direct-MLP` | $7.044 \times 10^{-6}$ | $1.092 \times 10^{-4}$ |
| $(3, 1)$ | `PT1` | **$9.873 \times 10^{-7}$** | **$6.986 \times 10^{-6}$** |
| $(3, 1)$ | `PT1-Res-MLP` | $1.084 \times 10^{-6}$ | $1.849 \times 10^{-5}$ |

## Contact

For questions regarding the code or manuscript, contact **Mirza Mudassar Hussain** at `mudasser.mh@gmail.com`.

## License

This project is released for academic and research use.
