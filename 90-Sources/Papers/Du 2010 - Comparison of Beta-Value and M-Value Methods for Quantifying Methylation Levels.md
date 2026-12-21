---
aliases:
  - Du 2010
  - Beta-value versus M-value
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Pan Du
  - Xiao Zhang
  - Chiang-Ching Huang
  - Nadereh Jafari
  - Warren A. Kibbe
  - Lifang Hou
  - Simon M. Lin
journal: BMC Bioinformatics
year: 2010
url: "https://doi.org/10.1186/1471-2105-11-587"
access: free
---

# Du 2010 - Comparison of Beta-Value and M-Value Methods for Quantifying Methylation Levels

> [!abstract]
> "Comparison of Beta-value and M-value methods for quantifying methylation levels by microarray analysis": the reference comparison of the two standard measures of CpG methylation on Illumina arrays.

## Why this source

Methylation arrays measure a methylated and an unmethylated intensity per CpG. This paper defines the two summaries used ever since, the Beta-value (a proportion between 0 and 1) and the M-value (a log ratio), explains why the Beta-value is named after the beta distribution, and shows which one suits statistical testing. It is the standard citation for choosing between them.

## Coverage

Citation: Du P, Zhang X, Huang CC, Jafari N, Kibbe WA, Hou L, Lin SM. "Comparison of Beta-value and M-value methods for quantifying methylation levels by microarray analysis". *BMC Bioinformatics* 11:587 (2010). doi:10.1186/1471-2105-11-587. Open access, PMC3012676.

| Part | Content | Vault notes |
|---|---|---|
| Definitions | Beta-value: methylated intensity over the sum of both intensities plus an offset (Illumina default 100); M-value: log2 ratio of methylated to unmethylated intensity | [[Beta Distribution]], [[DNA Methylation]] |
| Distribution | If probe intensities are gamma distributed, the Beta-value follows a beta distribution, hence its name | [[Beta Distribution]], [[Gamma Distribution]] |
| Comparison | Beta-values are compressed in the low (0 to 0.2) and high (0.8 to 1) ranges, which hides the bimodal shape; M-values are recommended for differential methylation analysis, Beta-values for reporting | [[Beta Distribution]], [[Differential Expression Analysis]] |

Cited in [[Beta Distribution]].

## How to use it

- L2: read the definitions of the two measures and the paragraph on the beta distribution, after [[Beta Distribution]].
- L3: read the comparison of the two measures in differential analysis before analysing methylation array data.

## Caveats

- Written for Illumina Infinium arrays of 2010; sequencing-based methylation levels ([[Bisulfite Sequencing]]) are proportions of reads, analysed with count models.
- The beta distribution of Beta-values rests on the assumption of gamma-distributed intensities, which the authors state as an assumption.
- Verified in this pass (web search): title, journal, volume, article number, year, DOI, PMC record, the offset of 100, the gamma-to-beta statement, the compression ranges and the recommendation quoted above.
