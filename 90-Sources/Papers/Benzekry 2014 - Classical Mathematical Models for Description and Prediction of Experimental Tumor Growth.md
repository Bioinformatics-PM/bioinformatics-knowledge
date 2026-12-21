---
aliases:
  - Benzekry 2014
  - Tumor growth models comparison
tags:
  - type/source
  - domain/mathematics
  - domain/biology
  - level/L2
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - Sébastien Benzekry
  - Clare Lamont
  - Afshin Beheshti
  - Amanda Tracz
  - John M. L. Ebos
  - Lynn Hlatky
  - Philip Hahnfeldt
journal: PLoS Computational Biology
year: 2014
url: "https://doi.org/10.1371/journal.pcbi.1003800"
access: free
---

# Benzekry 2014 - Classical Mathematical Models for Description and Prediction of Experimental Tumor Growth

> [!abstract]
> A systematic comparison of nine classical tumor growth models (including exponential, power law, Gompertz and generalized logistic) on two experimental mouse systems, showing that the model that describes data best is not necessarily the one that predicts best.

## Why this source

A clean, open-access case study of calibrating and comparing growth models on real longitudinal data, with descriptive and predictive performance assessed separately.

## Coverage

Citation: Benzekry S, Lamont C, Beheshti A, Tracz A, Ebos JML, Hlatky L, Hahnfeldt P. "Classical mathematical models for description and prediction of experimental tumor growth". *PLoS Computational Biology* 10(8):e1003800 (2014). doi:10.1371/journal.pcbi.1003800.

| Part | Content | Vault notes |
|---|---|---|
| Data | Ectopic syngeneic Lewis lung carcinoma and orthotopically xenografted human breast carcinoma in mice | [[Cancer]] |
| Models | Nine classical models, including exponential, power law, Gompertz and generalized logistic | [[Logistic Growth]], [[Exponential Growth]], [[Power Law]] |
| Results | Descriptive and predictive power did not coincide; generalized logistic best predicted the breast data; prediction was poor for the lung data; prior knowledge of parameter distributions improved forecasts | [[Logistic Growth]], [[Model Calibration]], [[Model Selection]] |

Cited in [[Logistic Growth]].

## How to use it

- L2: read the model definitions and the descriptive comparison.
- L3 to M1: read the prediction and the population-prior parts with [[Model Calibration]] and [[Bayesian Hierarchical Model]].

## Caveats

- Two mouse tumor systems; conclusions about which model is best are specific to them.
- Verified in this pass: authors, title, journal, volume, issue, article number, DOI and the main results of the abstract.
