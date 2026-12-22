---
aliases:
  - Martens et al. 2011
  - mzML paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Martens L
  - Chambers M
  - Sturm M
  - Kessner D
  - Levander F
  - Shofstahl J
  - et al.
journal: Molecular & Cellular Proteomics
year: 2011
url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC3013463"
access: free
---

# Martens 2011 - mzML - A Community Standard for Mass Spectrometry Data

> [!abstract]
> The publication of mzML, the open XML format of the HUPO Proteomics Standards Initiative that stores all the spectra of a mass spectrometry run together with their metadata.

## Why this source

mzML is the vendor-neutral file that proteomics pipelines read: knowing what it contains is knowing what a [[Mass Spectrum]] looks like as data.

## Coverage

Citation: Martens L, Chambers M, Sturm M, Kessner D, Levander F, Shofstahl J, et al. "mzML—a community standard for mass spectrometry data". *Molecular & Cellular Proteomics* 10(1):R110.000133 (2011; online August 2010).

| Part | Content | Vault notes |
|---|---|---|
| Origin | Developed by researchers, vendors and software developers under the HUPO PSI to replace the competing open formats mzXML and mzData; version 1.0.0 released on 1 June 2008 | [[Mass Spectrum]] |
| Content | One file holds all the information of a single MS run: the spectra and their metadata, described with a controlled vocabulary checked by validation tools | [[Mass Spectrum]], [[Bottom-Up Proteomics]] |

## How to use it

- L2: read the overview figure of the format's elements.
- L3: read the controlled-vocabulary section before writing a parser.

## Caveats

- Bibliographic data, origin, release date and the content row verified through the abstract and summaries; the encoding of the numeric arrays was not verified here: check the current specification on the HUPO-PSI site before parsing.
