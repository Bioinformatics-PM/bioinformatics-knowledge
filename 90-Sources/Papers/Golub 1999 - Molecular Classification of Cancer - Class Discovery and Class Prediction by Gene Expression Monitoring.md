---
aliases:
  - Golub et al. 1999
  - ALL-AML leukemia study
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - domain/biology
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Todd R. Golub
  - Donna K. Slonim
  - Pablo Tamayo
  - Christine Huard
  - Michelle Gaasenbeek
  - Jill P. Mesirov
  - Eric S. Lander
journal: Science
year: 1999
url: "https://doi.org/10.1126/science.286.5439.531"
access: partial
---

# Golub 1999 - Molecular Classification of Cancer - Class Discovery and Class Prediction by Gene Expression Monitoring

> [!abstract]
> The landmark microarray study that separated two acute leukemias from expression profiles alone, framing cancer classification as two problems: class prediction (supervised) and class discovery (unsupervised).

## Why this source

It is the classic first example of machine learning on gene expression, and its vocabulary ("class prediction", "class discovery") maps exactly onto supervised and unsupervised learning. Its design (a predictor built on one set of samples, then tested on an independent set) is still the model of an honest evaluation, and its data set became a standard teaching example.

## Coverage

Citation: Golub TR, Slonim DK, Tamayo P, Huard C, Gaasenbeek M, Mesirov JP, et al., Lander ES. "Molecular classification of cancer: class discovery and class prediction by gene expression monitoring". *Science* 286(5439):531-537 (15 October 1999). doi:10.1126/science.286.5439.531. The `authors` property lists the first six authors and the last author only (the middle authors were not verified here).

| Part | Content | Vault notes |
|---|---|---|
| Class prediction | An initial set of 38 bone marrow samples (27 acute lymphoblastic leukemia, ALL; 11 acute myeloid leukemia, AML) and expression of 6,817 genes; a predictor built from 50 informative genes correlated with the ALL/AML distinction; its accuracy assessed on an independent set of samples | [[Supervised Learning]], [[Classification]], [[Train-Test Split]] |
| Class discovery | Self-organizing maps grouped the samples into two clusters, without prior knowledge of the classes, that matched AML and ALL | [[Unsupervised Learning]], [[Clustering]] |

## How to use it

- L2: read the abstract and the description of the two problems while studying [[Supervised Learning]] and [[Unsupervised Learning]].
- L3: reproduce the class-prediction design on the public data set with a modern classifier and an independent test set.

## Caveats

- Verified in this pass (web search): the citation, the 38-sample initial set and its composition, the 6,817 genes, the 50-gene predictor, the independent test set and the self-organizing-map class discovery. The size of the independent set and the exact test accuracy were not verified here and are not cited.
- With far more genes than samples, the study is also a standard example of why gene selection must happen inside the training data ([[Feature Selection]]).
