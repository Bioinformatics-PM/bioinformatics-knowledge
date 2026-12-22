---
aliases:
  - Reactome Pathway Knowledgebase
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
  - level/M1
kind: database
tier: A
authors:
  - Marija Milacic
year: 2024
url: "https://reactome.org"
access: free
---

# Reactome

> [!abstract]
> A free, open-source, expert-curated knowledgebase that describes human biological processes as a network of molecular reactions grouped into pathways.

## Why this source

Reactome is the reaction-centric counterpart of [[KEGG]]: every step of a pathway is an event with explicit inputs, outputs, catalyst and regulators, so a Reactome pathway can be read directly as a bipartite graph of molecules and events, or reduced to the gene set of its entities for enrichment analysis.

## Coverage

Key publication: Milacic M, et al. "The Reactome Pathway Knowledgebase 2024". *Nucleic Acids Research* 52(D1):D672-D678 (2024). doi:10.1093/nar/gkad1025. Data model: reactome.org documentation pages and the data model glossary.

| Part | Content | Vault notes |
|---|---|---|
| Scope | Manual annotation focused on *Homo sapiens*; aims to describe the molecular function of every human protein within a reaction network | [[Biological Pathway]] |
| Events | A ReactionlikeEvent converts inputs into outputs; a Pathway is any grouping of related events. Reaction holds balanced reactions; BlackBoxEvent holds unbalanced ones (protein synthesis, degradation) and shortcuts | [[Biological Pathway]], [[Metabolic Network]] |
| Catalysis and regulation | A catalyst activity links the macromolecule that provides it to a [[Gene Ontology]] molecular function term; reactions can have positive and negative regulators | [[Enzyme]], [[Biological Pathway]] |
| Physical entities | Each form of a molecule is a separate entity; reactions include non-chemical events such as the association of proteins into a complex | [[Biological Pathway]] |
| Inferred events | When a human event is inferred from model-organism experiments, the model-organism reaction is annotated, the inferred human reaction is a separate event, and the inferential link is recorded | [[Biological Pathway]] |
| 2024 update | Progress toward annotating the human proteome; disease variants in pathway diagrams | [[Variant Annotation]] |

## How to use it

- **L2**: open one pathway, click a reaction and list its inputs, outputs, catalyst and regulators ([[Biological Pathway]]).
- **L3**: collect the genes of a pathway for [[Over-Representation Analysis]] and compare them with the [[KEGG]] pathway of the same name.
- **M1**: use the event-level data to build mechanistic models ([[Systems Biology Markup Language]]).

## Caveats

- Human-centred: check whether an event was observed in human cells or inferred from a model organism before relying on it. How pathways for other species are derived was not verified here.
- Verified in this pass (web search): the 2024 NAR citation, scope and curation statements, and the data-model statements above (documentation page and data model glossary). The institutions running the project and the release cadence were not verified.
