---
aliases:
  - Ewing and Green 1998
  - Phred II paper
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Brent Ewing
  - Phil Green
journal: Genome Research
year: 1998
url: "https://doi.org/10.1101/gr.8.3.186"
access: free
---

# Ewing 1998 - Base-Calling of Automated Sequencer Traces Using Phred - Error Probabilities

> [!abstract]
> The paper that gave every base call of the phred base caller an estimated probability of error, reported on a logarithmic scale as a quality value (a 1-in-1,000 error probability is quality 30): the origin of the Phred quality score used in every FASTQ file.

## Why this source

The Phred scale is used for base qualities, mapping qualities and variant qualities, and this is where it was defined, on Sanger sequencing traces, together with the idea that a base caller should output a probability and not only a base. It is the primary source behind [[Phred Quality Score]] and the historical starting point of [[Base Calling]].

## Coverage

Citation: Ewing B, Green P. "Base-calling of automated sequencer traces using phred. II. Error probabilities". *Genome Research* 8(3):186-194 (March 1998). doi:10.1101/gr.8.3.186. PMID 9521922. Companion paper: Ewing B, Hillier L, Wendl MC, Green P. "Base-calling of automated sequencer traces using phred. I. Accuracy assessment". *Genome Research* 8(3):175-185 (1998).

| Part | Content | Vault notes |
|---|---|---|
| Method | phred estimates a probability of error for each base call, as a function of parameters computed from the trace data | [[Base Calling]], [[Sanger Sequencing]] |
| Scale | Quality values are log-transformed error probabilities: a call with error probability 1/1000 gets quality 30 | [[Phred Quality Score]], [[FASTQ Format]] |
| Use | The error probabilities are used by the assembly program phrap and the finishing program consed | [[Phred Quality Score]] |
| Paper I | Accuracy assessment of the phred base calls themselves | [[Base Calling]] |

## How to use it

- L2: read the abstract and the definition of quality values, with [[Phred Quality Score]].
- L3: read how the error probabilities were checked against traces of known sequence, before [[Base Quality Score Recalibration]].

## Caveats

- Written for fluorescent Sanger traces of the 1990s; the trace parameters do not transfer to other platforms, the scale does.
- Verified in this pass (web search): title, authors, journal, volume, issue, pages, month, DOI, PMID, and the abstract's statements in the table; for paper I, authors and pages only. The list of trace parameters and the calibration procedure were not read in the full text: cite at article level.
