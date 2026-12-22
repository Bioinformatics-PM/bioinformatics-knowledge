---
aliases:
  - Waters 2009
tags:
  - type/source
  - domain/biology
  - domain/physics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Jennifer C. Waters
journal: The Journal of Cell Biology
year: 2009
url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC2712964"
access: free
---

# Waters 2009 - Accuracy and Precision in Quantitative Fluorescence Microscopy

> [!abstract]
> A practical review of the sources of error in quantitative fluorescence microscopy (specimen, microscope and detector) and of how the signal-to-noise ratio, set by Poisson photon noise and detector noise, limits precision.

## Why this source

Written for cell biologists who measure intensities in images. It connects the statistics of photon counting to everyday choices (exposure, camera, background), which makes it the right companion to the probability of [[Shot Noise]].

## Coverage

Citation: Waters JC. "Accuracy and precision in quantitative fluorescence microscopy". *Journal of Cell Biology* 185(7):1135-1148 (2009). doi:10.1083/jcb.200903097.

| Part | Content | Vault notes |
|---|---|---|
| Error sources | Errors introduced by the specimen, the microscope and the detector | [[Shot Noise]], [[Fluorescence Microscopy]] |
| Noise | Poisson noise, intrinsic to photon counting, with a standard deviation equal to the square root of the number of detected photons; it cannot be removed, but collecting more photons raises the SNR | [[Shot Noise]] |
| Detector | Additional variance from detector electronics, mainly thermal and readout noise of CCD cameras; values from the manufacturer's specification sheets | [[Shot Noise]] |
| Precision | Precision is limited by the signal-to-noise ratio of the digital image | [[Shot Noise]] |

Cited in [[Shot Noise]].

## How to use it

- L2: read the noise and signal-to-noise sections next to [[Shot Noise]].
- L3: use the rest as a checklist before quantifying fluorescence images.

## Caveats

- Verified in this pass (December 2026) through PubMed Central and the abstract record; not every section was read.
- Cameras have changed since 2009 (sCMOS); the noise principles have not.
