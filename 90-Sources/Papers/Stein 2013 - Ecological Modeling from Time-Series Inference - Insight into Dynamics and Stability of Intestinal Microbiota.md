---
aliases:
  - Stein 2013
  - gLV inference of gut microbiota
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - domain/mathematics
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - Richard R. Stein
  - Vanni Bucci
  - Nora C. Toussaint
  - Charlie G. Buffie
  - Gunnar Rätsch
  - Eric G. Pamer
  - Chris Sander
  - João B. Xavier
journal: PLoS Computational Biology
year: 2013
url: "https://doi.org/10.1371/journal.pcbi.1003388"
access: free
---

# Stein 2013 - Ecological Modeling from Time-Series Inference - Insight into Dynamics and Stability of Intestinal Microbiota

> [!abstract]
> Inference of a generalized Lotka-Volterra model, extended with external perturbations, from time series of mouse intestinal microbiota after antibiotic treatment and *Clostridium difficile* infection.

## Why this source

An early, influential example of fitting a mechanistic ecological model (gLV) to microbiome sequencing time series, with the inference posed as regularized linear regression on discretized equations.

## Coverage

Citation: Stein RR, Bucci V, Toussaint NC, Buffie CG, Rätsch G, Pamer EG, Sander C, Xavier JB. "Ecological modeling from time-series inference: insight into dynamics and stability of intestinal microbiota". *PLoS Computational Biology*, e1003388 (December 2013). doi:10.1371/journal.pcbi.1003388.

| Part | Content | Vault notes |
|---|---|---|
| Model | Generalized Lotka-Volterra dynamics extended with time-variable external perturbations (antibiotics) | [[Lotka-Volterra Model]] |
| Inference | Discretized equations solved with Tikhonov regularization on time-series metagenomic data | [[Lotka-Volterra Model]], [[Ridge Regression]] |
| Results | Stability analysis suggests intrinsically stable microbiota, explaining persistent shifts after perturbation; a subnetwork of bacterial groups associated with protection against *C. difficile* | [[Lotka-Volterra Model]], [[Microbiome]] |

Cited in [[Lotka-Volterra Model]].

## How to use it

- M1: read the methods with the Frontier section of [[Lotka-Volterra Model]], then reimplement the regression on simulated data.

## Caveats

- Mouse data with few time points per condition; interaction estimates are uncertain.
- Verified in this pass: authors, title, journal, date, DOI and the main points of the abstract. Volume and issue were not checked.
