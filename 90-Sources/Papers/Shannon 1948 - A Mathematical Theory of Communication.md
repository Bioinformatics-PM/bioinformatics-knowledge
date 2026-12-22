---
aliases:
  - Shannon 1948
tags:
  - type/source
  - domain/computer-science
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Claude E. Shannon
journal: Bell System Technical Journal
year: 1948
url: "https://doi.org/10.1002/j.1538-7305.1948.tb01338.x"
access: partial
---

# Shannon 1948 - A Mathematical Theory of Communication

> [!abstract]
> The founding paper of information theory: it defines the entropy of a source, measures information in bits, and proves that entropy is the limit of lossless compression and that reliable communication over a noisy channel is possible below its capacity.

## Why this source

Every information measure used in sequence analysis (entropy of a motif column, relative entropy of a scoring matrix, mutual information between alignment columns) descends from this paper. Its early sections are readable at L2 and give the reasons for the logarithmic form, not only the formula.

## Coverage

Citation: Shannon CE. "A mathematical theory of communication". *Bell System Technical Journal* 27(3):379-423 (July 1948), doi:10.1002/j.1538-7305.1948.tb01338.x, and 27(4):623-656 (October 1948), doi:10.1002/j.1538-7305.1948.tb00917.x.

| Part | Content | Vault notes |
|---|---|---|
| Discrete noiseless systems | Entropy $H = -K\sum p_i \log p_i$ as the measure of choice or uncertainty, its properties, and the theorem that this form is the only one meeting a few natural requirements; information in bits | [[Shannon Entropy]] |
| Joint and conditional entropy | Entropy of two variables, conditional entropy, the inequality $H(X,Y) \le H(X) + H(Y)$ | [[Shannon Entropy]], [[Mutual Information]] |
| Coding | Entropy as the lower bound on the average number of bits per symbol of a lossless code | [[Data Compression]] |
| Noisy channels | Channel capacity and the noisy-channel coding theorem | [[Mutual Information]] |

## How to use it

- L2: read the definition of entropy, its listed properties and the justification of the logarithm, alongside [[Shannon Entropy]].
- L3: read the coding results after [[Data Compression]]; the continuous-channel part can be skipped for biology.

## Caveats

- Published in two parts (July and October 1948), each with its own DOI; the publisher version is paid, but copies with the journal pagination are hosted by several universities.
- Verified in this pass (web search): authors, title, journal, volume, issues, pages, both DOIs, and the existence of university-hosted full texts. The content summary in the table follows the paper's well-known structure; section numbers were not re-checked.
