---
aliases:
  - Haematopoiesis
  - Hemopoiesis
  - Blood Cell Formation
  - Hématopoïèse
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Blood]]"
  - "[[Stem Cell]]"
  - "[[Cell Differentiation]]"
  - "[[Cell Signaling]]"
  - "[[Homeostasis]]"
related:
  - "[[Immune System]]"
  - "[[Lymphocyte]]"
  - "[[Innate Immunity]]"
  - "[[Cell Type]]"
  - "[[Cell Type Annotation]]"
  - "[[Trajectory Inference]]"
  - "[[Single-Cell RNA Sequencing]]"
  - "[[Flow Cytometry]]"
  - "[[Tree (Graph Theory)]]"
  - "[[Absorbing Markov Chain]]"
  - "[[Somatic Mutation]]"
projects: []
sources:
  - "[[Anatomy and Physiology 2e (OpenStax)]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Janeway's Immunobiology (Murphy)]]"
  - "[[Laurenti 2018 - From Haematopoietic Stem Cells to Complex Differentiation Landscapes]]"
  - "[[Trapnell 2014 - The Dynamics and Regulators of Cell Fate Decisions Are Revealed by Pseudotemporal Ordering of Single Cells]]"
---

# Hematopoiesis

> [!abstract]
> Hematopoiesis is the continuous production of all blood cells from a small pool of hematopoietic stem cells in the bone marrow, through a branching series of progenitors whose choices narrow step by step until each cell becomes an erythrocyte, a platelet-making megakaryocyte, a myeloid leukocyte or a lymphocyte.

## Definition

**Hematopoiesis** (or hemopoiesis) is the formation of the formed elements of [[Blood]] (erythrocytes, leukocytes and platelets) from **hematopoietic stem cells (HSCs)**, multipotent [[Stem Cell|stem cells]] that self-renew and give rise to every blood cell type. After birth it takes place mainly in the red bone marrow.[^ap18][^alberts][^jw]

## Why it matters

- **The test case of trajectory inference.** Bone marrow and blood single-cell data contain every stage from stem cell to mature cell, so hematopoiesis is where [[Trajectory Inference]] methods are developed and benchmarked, and where the tree picture is being revised into a continuous landscape.[^laurenti]
- **Naming cells in single-cell data.** Annotating a bone marrow dataset ([[Cell Type Annotation]]) needs the lineage tree to name intermediate progenitors, not only mature [[Cell Type|cell types]].
- **Blood counts are fluxes.** A complete blood count is a snapshot of a steady state where production equals removal; reading anemia or low platelet counts means asking which side of the balance changed ([[Homeostasis]]).
- **Mutations inherit the tree.** A [[Somatic Mutation]] in an HSC is passed to every descendant, so its presence in several lineages places it at or above their last shared progenitor (Exercise 4).

## Core (L2)

### Where and when

Before birth, blood cells are made successively in the yolk sac, the fetal liver and spleen, and finally the bone marrow; after birth, most hematopoiesis occurs in the red bone marrow.[^ap18] HSCs divide rarely; their committed descendants divide many times as they mature, multiplying the output of each stem cell division (transit amplification, see [[Stem Cell]]).[^alberts]

### The lineage tree

The classic model has two first branches: a **myeloid** branch, which gives erythrocytes, megakaryocytes (and from them platelets), granulocytes and monocytes, and a **lymphoid** branch, which gives B cells, T cells and natural killer cells.[^ap18][^jw]

```mermaid
flowchart TD
  HSC["Hematopoietic stem cell (HSC)<br/>self-renewing, multipotent"] --> MPP["Multipotent progenitor (MPP)"]
  MPP --> CMP["Common myeloid progenitor (CMP)"]
  MPP --> CLP["Common lymphoid progenitor (CLP)"]
  CMP --> MEP["Megakaryocyte-erythroid<br/>progenitor (MEP)"]
  CMP --> GMP["Granulocyte-macrophage<br/>progenitor (GMP)"]
  MEP --> E["Erythrocyte<br/>(nucleus expelled)"]
  MEP --> MK["Megakaryocyte"]
  MK --> PLT["Platelets<br/>(cell fragments)"]
  GMP --> N["Neutrophil"]
  GMP --> EO["Eosinophil"]
  GMP --> BA["Basophil"]
  GMP --> MO["Monocyte"]
  MO --> MAC["Macrophage<br/>(in tissues)"]
  CLP --> B["B cell<br/>(matures in bone marrow)"]
  CLP --> T["T cell<br/>(matures in thymus)"]
  CLP --> NK["NK cell"]
```

Sources for the tree: [^jw][^ap18]; the multipotent progenitor stage between HSCs and the committed progenitors follows [^laurenti]. Dendritic cells and mast cells also derive from HSCs and are omitted for clarity.[^jw]

Rules that the tree encodes:

1. **Potency narrows.** Each step restricts the set of cell types a cell can still produce ([[Cell Differentiation]]).
2. **Maturation happens on the way.** Precursors named with the suffix *-blast* (erythroblast, myeloblast, lymphoblast) mature through recognizable stages; erythroid precursors fill with hemoglobin and expel their nucleus, entering blood as immature reticulocytes that finish maturing into erythrocytes in the circulation.[^ap18]
3. **Some cells finish elsewhere.** T cell precursors leave the marrow and mature in the thymus; monocytes leave the blood and become macrophages in tissues ([[Lymphocyte]], [[Innate Immunity]]).[^jw]
4. **Platelets are pieces.** A megakaryocyte does not divide into platelets: it sheds fragments of its cytoplasm into the blood.[^ap18]

### Regulation by growth factors

Production is tuned by **hematopoietic growth factors**, signaling proteins that act on specific progenitors ([[Cell Signaling]]):[^ap18][^alberts]

| Factor | Made by | Main target |
|---|---|---|
| Erythropoietin (EPO) | Kidney, in response to low blood oxygen | Erythroid progenitors |
| Thrombopoietin | Liver | Megakaryocytes, hence platelets |
| Colony-stimulating factors (CSFs) | Various cells, including immune cells | Granulocyte and macrophage progenitors |
| Interleukins | Immune cells | Several lineages, including lymphocytes |

Sources for the table: [^ap18][^alberts]. The EPO loop is a negative feedback in the sense of [[Homeostasis]]: low oxygen raises EPO, which raises erythrocyte production, which restores oxygen delivery and lowers EPO.[^ap18] The colony-stimulating factors owe their name to the assay that found them: progenitors placed in a semi-solid culture form colonies of differentiated cells only when the right factor is present.[^alberts]

### Production balances removal

Erythrocytes circulate for about 120 days before macrophages remove them.[^ap18] At steady state, production equals the number of cells divided by their lifespan, which with order-of-magnitude values (5 L of blood, $5 \times 10^6$ erythrocytes per µL) gives about $2.4 \times 10^6$ new erythrocytes per second (Computational representation).

## Advanced (L3)

- **An HSC is defined by what it does.** The functional test is transplantation: marrow cells injected into an animal whose own blood-forming cells were destroyed by irradiation rescue it and rebuild all blood lineages, which can be traced back to single donor stem cells.[^alberts] Marker-based definitions (sorting by surface proteins with [[Flow Cytometry]]) are proxies for this function.
- **Choices are made by regulators.** Growth factors support survival and proliferation, while lineage choice is implemented by transcription regulators that turn on one program and shut down the alternatives, the switch logic of [[Cell Differentiation#Advanced (L3)]].[^alberts]
- **Two speeds of renewal.** Erythrocytes live months, platelets and many granulocytes days or less, so the marrow output is dominated by short-lived cells; a production defect shows first in the shortest-lived lineages.[^ap18][^alberts]
- **Graph view.** The tree is a rooted [[Tree (Graph Theory)|tree]]: the potency of a node is the set of leaves below it, and the last shared progenitor of two cell types is their lowest common ancestor (Mathematical representation).

## Frontier (M1)

- **From tree to landscape.** Recent results challenge the boundaries between stem and progenitor populations, the timing of fate decisions and the share of stem versus multipotent progenitors in normal blood production. Single-cell transcriptomic snapshots since 2016 indicate a continuum of differentiation, and the competing structures proposed no longer fit one rigid branching tree.[^laurenti] A sorted "progenitor" population is therefore a mixture of cells at different points of that continuum.
- **Pseudotime.** Ordering single cells by transcriptional progress turns a snapshot into a continuous trajectory, the approach introduced with Monocle ([[Trajectory Inference]]).[^trapnell] Bone marrow is the natural input: all stages coexist in one sample, but directions and branch points still come from prior knowledge such as known mature markers.
- **What this changes for annotation.** With a continuum, "cell type" labels for progenitors become regions of a landscape; reporting the position (pseudotime, branch probabilities) is often more honest than a hard label ([[Cell Type Annotation]]).

## Mathematical representation

**Tree.** The lineage model is a rooted directed tree $\mathcal{T} = (V, E)$ with root HSC and leaves $L \subset V$ (mature types). The **potency** of a node is
$$\pi(v) = \{\ell \in L : \ell \text{ is reachable from } v\},$$
and an edge $(u, v)$ always satisfies $\pi(v) \subsetneq \pi(u)$ (strict restriction). The **last shared progenitor** of two types is their lowest common ancestor.

> [!tip] In plain words
> The potency of a cell is the list of mature types it can still become. Follow every arrow down from it and write down the endpoints reached. The root reaches them all; a mature cell reaches only itself.

**Fate probabilities and amplification.** Let $p_{uv}$ be the probability that a cell at node $u$ commits to child $v$ ($\sum_v p_{uv} = 1$), and $a_\ell$ the number of mature cells produced per committed precursor of leaf $\ell$ (for $k$ symmetric divisions, $a_\ell = 2^k$). The expected output of type $\ell$ per commitment event at the root is
$$O_\ell = a_\ell \prod_{(u,v) \in \text{path}(\text{root}, \ell)} p_{uv},$$
and the composition of the output is $O_\ell / \sum_m O_m$. Choices are probabilities along paths, as in an [[Absorbing Markov Chain]] whose absorbing states are the mature types.

> [!tip] In plain words
> Multiply the probabilities of each choice along the path to the cell type (that is Π), then multiply by the number of cells made at the end. Choices of 0.5 and 0.2, then 1,000 cells per precursor, give 100 cells on average.

**Steady state.** For a cell type with $N$ cells in circulation and mean lifespan $T$, production must equal removal: $R = N / T$.

## Computational representation

The tree as a dictionary of children; potency by recursion, last shared progenitor by walking up the parents, and the steady-state production of erythrocytes.

```python
TREE = {                      # classic textbook tree, simplified (children of each node)
    "HSC": ["MPP"],
    "MPP": ["CMP", "CLP"],
    "CMP": ["MEP", "GMP"],
    "MEP": ["erythrocyte", "megakaryocyte"],
    "megakaryocyte": ["platelet"],
    "GMP": ["neutrophil", "eosinophil", "basophil", "monocyte"],
    "CLP": ["B cell", "T cell", "NK cell"],
}
PARENT = {child: parent for parent, kids in TREE.items() for child in kids}


def potency(node: str) -> set[str]:
    """Mature cell types reachable from node (the leaves of its subtree)."""
    kids = TREE.get(node, [])
    return {node} if not kids else set().union(*(potency(k) for k in kids))


def ancestors(node: str) -> list[str]:
    path = [node]
    while path[-1] in PARENT:
        path.append(PARENT[path[-1]])
    return path


def last_shared_progenitor(a: str, b: str) -> str:
    """Lowest common ancestor of two cell types in the tree."""
    seen = set(ancestors(a))
    return next(x for x in ancestors(b) if x in seen)


print(sorted(potency("CMP")))
print(sorted(potency("CLP")))
print(potency("MEP") < potency("CMP") < potency("HSC"))
for a, b in (("erythrocyte", "platelet"), ("neutrophil", "monocyte"), ("neutrophil", "B cell")):
    print(a, "+", b, "->", last_shared_progenitor(a, b))

# Steady state: production = number in blood / lifespan
blood_l, rbc_per_ul, rbc_life_days = 5.0, 5e6, 120     # volume and count assumed, lifespan sourced
n_rbc = rbc_per_ul * 1e6 * blood_l
print(f"RBC in blood: {n_rbc:.1e}; production: {n_rbc / (rbc_life_days * 86400):.2e} per second")
```

```text
['basophil', 'eosinophil', 'erythrocyte', 'monocyte', 'neutrophil', 'platelet']
['B cell', 'NK cell', 'T cell']
True
erythrocyte + platelet -> MEP
neutrophil + monocyte -> GMP
neutrophil + B cell -> MPP
RBC in blood: 2.5e+13; production: 2.41e+06 per second
```

The `<` between sets tests strict inclusion: potency shrinks along every path, as the model requires.

## Worked example

> [!example] Locating a block in the tree (invented case)
> A child's blood shows normal erythrocytes, platelets, neutrophils and monocytes, but almost no B, T or NK cells.
> 1. **Missing set**: {B cell, T cell, NK cell} = $\pi(\text{CLP})$, exactly the potency of the common lymphoid progenitor.
> 2. **Intact set**: $\pi(\text{CMP})$ is fully present, so the HSC and MPP work and the myeloid branch is untouched.
> 3. **Hypothesis**: the defect acts at or just below the CLP (its formation, survival or the first lymphoid steps), not in the HSC, whose failure would hit all lineages.
> 4. **Contrast**: if only T cells were missing, the CLP would be fine and the thymus or T cell maturation would be suspect.
> 5. **Data check**: in a bone marrow single-cell dataset, cells would stop along the lymphoid trajectory at the stage of the block, while myeloid trajectories run to completion.

## Common misconceptions

> [!warning] "Lymphocytes are made in the lymph nodes"
> They come from HSCs in the bone marrow; B cells mature there and T cells in the thymus. Lymph nodes are where mature lymphocytes meet antigens and where activated ones multiply.[^jw]

> [!warning] "Blood cells renew themselves by dividing in the blood"
> Erythrocytes and platelets have no nucleus and cannot divide; neutrophils are terminally differentiated. Replacement comes from the marrow.[^ap18] Activated lymphocytes are the exception: they proliferate as clones ([[Adaptive Immunity]]).

> [!warning] "The tree is a fixed sequence of discrete cell types"
> It is a model. Single-cell data show a continuum, with sorted progenitor populations mixing cells of different potential.[^laurenti]

## Exercises

> [!question] Exercise 1 (L2)
> For each cell type, give the branch (myeloid or lymphoid) and the last committed progenitor in the tree: erythrocyte, platelet, eosinophil, macrophage, NK cell, T cell.

> [!success]- Solution
> Erythrocyte: myeloid, MEP. Platelet: myeloid, MEP (through the megakaryocyte). Eosinophil: myeloid, GMP. Macrophage: myeloid, GMP (through the monocyte). NK cell and T cell: lymphoid, CLP.

> [!question] Exercise 2 (L2)
> Predict the EPO level and the erythrocyte production (a) after several weeks at high altitude, (b) in chronic kidney failure. Justify with the feedback loop.

> [!success]- Solution
> (a) Low oxygen raises EPO, erythrocyte production rises and the hematocrit increases until oxygen delivery is restored. (b) The kidney makes EPO, so a failing kidney makes too little; production falls and anemia follows even though the marrow itself is normal.[^ap18]

> [!question] Exercise 3 (L2)
> Assume 5 L of blood, 250,000 platelets per µL and a platelet lifespan of 10 days (assumed values). How many platelets must be made per day and per second?

> [!success]- Solution
> $N = 2.5 \times 10^5 \times 10^6 \times 5 = 1.25 \times 10^{12}$ platelets. $R = N / T = 1.25 \times 10^{11}$ per day, or $1.45 \times 10^6$ per second: the same order as erythrocytes, from far fewer cells in blood, because they live 12 times shorter.

> [!question] Exercise 4 (L3)
> A somatic mutation is found in a patient's neutrophils and monocytes but not in erythrocytes, platelets or lymphocytes. Where in the tree did it most likely arise? Use `last_shared_progenitor`.

> [!success]- Solution
> `last_shared_progenitor("neutrophil", "monocyte")` returns `GMP`. A mutation in a GMP would reach all GMP descendants (including eosinophils and basophils, worth checking) and none outside $\pi(\text{GMP})$, matching the observation. A mutation in the CMP would also appear in erythrocytes and platelets, and one in the HSC in all lineages.

> [!question] Exercise 5 (L3, Python)
> With invented fate probabilities (MPP: CMP 0.8, CLP 0.2; CMP: MEP 0.5, GMP 0.5; MEP: erythrocyte 0.7, megakaryocyte 0.3; GMP: neutrophil 0.7, eosinophil 0.1, basophil 0.05, monocyte 0.15; CLP: B 0.4, T 0.4, NK 0.2) and amplifications ($2^{10}$ erythrocytes per committed precursor, 2000 platelets per megakaryocyte, $2^8$ per granulocyte and T cell precursor, $2^6$ for monocytes, B and NK cells), compute the output composition. Then add one division to the neutrophil branch.

> [!success]- Solution
> ```python
> FATE = {"MPP": {"CMP": 0.8, "CLP": 0.2}, "CMP": {"MEP": 0.5, "GMP": 0.5},
>         "MEP": {"erythrocyte": 0.7, "megakaryocyte": 0.3}, "megakaryocyte": {"platelet": 1.0},
>         "GMP": {"neutrophil": 0.7, "eosinophil": 0.1, "basophil": 0.05, "monocyte": 0.15},
>         "CLP": {"B cell": 0.4, "T cell": 0.4, "NK cell": 0.2}, "HSC": {"MPP": 1.0}}
> AMPLIFY = {"erythrocyte": 2 ** 10, "platelet": 2000, "neutrophil": 2 ** 8, "eosinophil": 2 ** 8,
>            "basophil": 2 ** 8, "monocyte": 2 ** 6, "B cell": 2 ** 6, "T cell": 2 ** 8, "NK cell": 2 ** 6}
>
> def output_per_commitment(amplify):     # uses PARENT from the code above
>     out = {}
>     for leaf in AMPLIFY:
>         prob, node = 1.0, leaf
>         while node != "HSC":
>             prob *= FATE[PARENT[node]][node]
>             node = PARENT[node]
>         out[leaf] = prob * amplify[leaf]
>     return out
>
> def shares(out):
>     total = sum(out.values())
>     return {k: round(100 * v / total, 1) for k, v in out.items()}
>
> print(shares(output_per_commitment(AMPLIFY)))
> print(shares(output_per_commitment(dict(AMPLIFY, neutrophil=2 ** 9)))["neutrophil"])
> # {'erythrocyte': 44.4, 'platelet': 37.2, 'neutrophil': 11.1, 'eosinophil': 1.6, 'basophil': 0.8,
> #  'monocyte': 0.6, 'B cell': 0.8, 'T cell': 3.2, 'NK cell': 0.4}
> # 20.0
> ```
> One extra division nearly doubles the neutrophil share (11.1 % to 20.0 %) without any change in fate choice. Output composition alone cannot tell whether a factor such as G-CSF acted on choices or on proliferation; tracing clones or measuring progenitor proportions is needed.

> [!question] Exercise 6 (M1)
> A bone marrow single-cell dataset shows a continuous band of cells from HSC-like to erythroid profiles, and a sorted "MEP" population spreads along half of that band. What does this imply for (a) annotating cells as MEP, (b) testing differential expression "MEP versus CMP"?

> [!success]- Solution
> (a) "MEP" is a gate on a continuum, not a discrete state; label cells by their position (pseudotime along the erythroid branch, or branch probabilities) and report the gate as an approximation.[^laurenti] (b) Comparing two overlapping, heterogeneous gates mixes stage differences with gating choices; model expression as a function of pseudotime instead, and treat the result as dependent on the trajectory inferred ([[Trajectory Inference]]).

## Mastery checklist

- [ ] 1 Recognized: I can say where blood cells are made and draw the myeloid and lymphoid branches of the tree.
- [ ] 2 Understood: I can explain potency restriction, transit amplification, the role of EPO and other growth factors, and the steady-state balance of production and removal.
- [ ] 3 Practiced: I can represent the tree in code, compute potencies and last shared progenitors, and compute output compositions and production rates.
- [ ] 4 Applied: I can annotate a bone marrow or blood single-cell dataset along the lineage tree and place a somatic mutation in it.
- [ ] 5 Explained: I can teach why the discrete tree is being replaced by a continuous landscape, and what that changes for cell type labels and trajectory analysis.

## References

[^ap18]: [[Anatomy and Physiology 2e (OpenStax)]], ch. 18 "The Cardiovascular System: Blood" (sites of hemopoiesis before and after birth, myeloid and lymphoid lines, blast precursors, reticulocytes and loss of the erythrocyte nucleus, megakaryocytes and platelets, hemopoietic growth factors: erythropoietin from the kidney, thrombopoietin from the liver, colony-stimulating factors and interleukins, erythrocyte lifespan of about 120 days and removal by macrophages).
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of hemopoiesis: multipotent stem cells in the bone marrow and committed progenitors, rescue of irradiated animals by marrow transplantation, colony assays and colony-stimulating factors, erythropoietin, transcription regulators in lineage choice, short lifespans of blood cells.
[^jw]: [[Janeway's Immunobiology (Murphy)]], 10th ed. (2022), origin of the cellular elements of blood from hematopoietic stem cells: common myeloid and common lymphoid progenitors, megakaryocyte-erythroid and granulocyte-macrophage progenitors, dendritic cells and mast cells, maturation of B cells in the bone marrow and T cells in the thymus, monocytes becoming macrophages in tissues.
[^laurenti]: [[Laurenti 2018 - From Haematopoietic Stem Cells to Complex Differentiation Landscapes]], *Nature* 553:418-426.
[^trapnell]: [[Trapnell 2014 - The Dynamics and Regulators of Cell Fate Decisions Are Revealed by Pseudotemporal Ordering of Single Cells]], *Nature Biotechnology* 32:381-386.
