---
aliases:
  - Barabási-Albert model paper
  - Barabási and Albert 1999
tags:
  - type/source
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Albert-László Barabási
  - Réka Albert
journal: Science
year: 1999
url: "https://arxiv.org/abs/cond-mat/9910332"
access: free
---

# Barabási 1999 - Emergence of Scaling in Random Networks

> [!abstract]
> The paper that proposed growth plus preferential attachment as the generic mechanism behind power-law ("scale-free") degree distributions of large networks.

## Why this source

The origin of the Barabási-Albert model and of the term scale-free network as used in network biology. Short, readable, and the reference point for every later debate about scale-free claims.

## Coverage

Citation: Barabási A-L, Albert R. "Emergence of scaling in random networks". *Science* 286:509-512 (October 1999). Preprint arXiv:cond-mat/9910332 (free).

| Part | Content | Vault notes |
|---|---|---|
| Observation | Connectivity (degree) distributions of several large networks follow power laws | [[Degree Distribution]], [[Power Law]] |
| Mechanism | (i) networks grow by adding vertices; (ii) new vertices attach preferentially to well-connected vertices, with probability depending on the degree $k_i$ | [[Scale-Free Network]] |
| Contrast | The Erdős-Rényi random graph has neither growth nor preferential attachment | [[Random Graph]] |

## How to use it

- L2: read the abstract and the model definition after [[Degree Distribution]].
- L3: read it with [[Broido 2019 - Scale-Free Networks Are Rare]] and [[Clauset 2009 - Power-Law Distributions in Empirical Data]] for the statistical debate.

## Caveats

- The empirical power laws of 1999 were fitted by methods now considered unreliable (see [[Power Law]]); use the paper for the model, not for the exponents of real networks.
- Verified in this pass (web search): authors, title, journal, volume, pages, month, arXiv identifier, and the two mechanisms. The full text was not read.
