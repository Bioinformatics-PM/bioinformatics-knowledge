---
aliases:
  - Thompson 2002
  - Thompson Larson Webb 2002
tags:
  - type/source
  - domain/physics
  - domain/statistics
  - level/L2
  - level/L3
  - level/M1
kind: paper
tier: S
authors:
  - Russell E. Thompson
  - Daniel R. Larson
  - Watt W. Webb
journal: Biophysical Journal
year: 2002
url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC1302065"
access: free
---

# Thompson 2002 - Precise Nanometer Localization Analysis for Individual Fluorescent Probes

> [!abstract]
> The analysis of how precisely the centre of the image of a single fluorescent particle can be located, with a least-squares Gaussian fit and a formula for the localization error as a function of photon number, pixel size and background.

## Why this source

Its localization-precision formula is the standard first estimate in single-particle tracking and localization microscopy; it explains why precision is about an order of magnitude better than resolution and how it scales with the number of photons.

## Coverage

Citation: Thompson RE, Larson DR, Webb WW. "Precise nanometer localization analysis for individual fluorescent probes". *Biophysical Journal* 82(5):2775-2783 (2002). doi:10.1016/S0006-3495(02)75618-X.

| Part | Content | Vault notes |
|---|---|---|
| Claim | Centroid-type analysis localizes individual fluorescent particles and molecules about an order of magnitude more precisely than the microscope's resolution | [[Super-Resolution Microscopy]] |
| Method and tests | Least-squares fit of a Gaussian; tests on images of 30 nm fluorescent beads and Monte Carlo simulations | [[Super-Resolution Microscopy]] |
| Formula | Localization error from photon count, PSF width, pixel size and background noise | [[Super-Resolution Microscopy]], [[Shot Noise]] |

Cited in [[Super-Resolution Microscopy]].

## How to use it

- L2: the scaling with $1/\sqrt{N}$; L3 to M1: the background and pixelation terms, then later refinements of the formula.

## Caveats

- Verified in this pass (December 2026) through the PubMed Central record, abstract and bibliographic records.
- Later work revised the formula (for maximum-likelihood fitting and for camera noise): use it as a first estimate.
