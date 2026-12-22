---
aliases:
  - Molecular Graphics
  - Structure Visualization
  - Molecular Viewer
  - Visualisation moléculaire
tags:
  - type/technique
  - domain/bioinformatics
  - domain/chemistry
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Protein Structure]]"
  - "[[PDB Format]]"
  - "[[Protein Tertiary Structure]]"
  - "[[Protein Quaternary Structure]]"
  - "[[Hydrogen Bond]]"
related:
  - "[[Root-Mean-Square Deviation]]"
  - "[[Kabsch Algorithm]]"
  - "[[Ramachandran Plot]]"
  - "[[Secondary Structure Assignment]]"
  - "[[Hydropathy Plot]]"
  - "[[Solvent Accessible Surface Area]]"
  - "[[Contact Map]]"
  - "[[Missense Mutation]]"
  - "[[Structure Model Quality Assessment]]"
  - "[[Molecular Docking]]"
projects: []
sources:
  - "[[UCSF ChimeraX]]"
  - "[[PyMOL]]"
  - "[[RCSB Protein Data Bank]]"
  - "[[Worldwide Protein Data Bank]]"
  - "[[AlphaFold Protein Structure Database]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Kabsch 1983 - Dictionary of Protein Secondary Structure]]"
---

# Molecular Visualization

> [!abstract]
> A molecular viewer turns the atom table of a structure file into pictures you can question: cartoons for the fold, sticks for a binding site, surfaces for pockets and interfaces, and measured distances for contacts. Every picture is the answer to a selection and a threshold, which you should be able to write down as commands.

## Purpose

Answer the first questions asked of any structure: how many chains and ligands it has, how the chain folds, which residues line a pocket or an interface, what a ligand touches, where a [[Missense Mutation|missense variant]] falls, and whether two structures of the same protein agree.

## Why it matters

- **Checking before computing.** A structure is a table of coordinates ([[PDB Format]]); a viewer is the fastest way to see a missing loop, an unexpected ligand or a wrong chain before any statistics are computed on it.
- **Variant interpretation.** Locating a residue in the core, at the surface, at a subunit interface or next to a ligand is the first structural argument about a variant's effect ([[Protein Tertiary Structure]], [[Protein Quaternary Structure]]).
- **Trusting models.** RCSB.org shows experimental entries and computed models side by side, so you must check which one you are looking at;[^rcsb] predicted models are shown with per-residue confidence colouring and a predicted aligned error plot.[^afdb]
- **Reproducibility.** ChimeraX and PyMOL are driven by commands; a command file is a protocol that someone else can rerun, unlike a sequence of mouse clicks.[^chimerax][^pymol]

## Principle

A viewer reads the atom records (name, residue, chain, coordinates in Å) and draws each atom or residue in a chosen **representation**; questions are answered by **selections**, predicates evaluated on the atom table, and by **measurements**, distances computed from coordinates.

| Representation | Drawn from | Question it answers |
|---|---|---|
| Lines or sticks | atoms and covalent bonds | chemistry of a site, side-chain conformations |
| Spheres | atoms scaled to their size | packing, steric fit |
| Cartoon (ribbon) | backbone trace and a secondary structure assignment | fold, topology, domains |
| Surface | an envelope around the atoms | pockets, interfaces, exposure ([[Solvent Accessible Surface Area]]) |
| Distances, hydrogen bonds, contacts | pairwise distances and thresholds | specific interactions |

Cartoons need helices and strands: they come from the file's annotation or from an assignment computed on the coordinates, as DSSP does from backbone hydrogen-bond patterns ([[Secondary Structure Assignment]]).[^dssp] Rotating the view moves the camera, not the atoms: distances measured in a viewer do not depend on how the molecule is oriented on screen (Exercise 3).

## Protocol overview

```mermaid
flowchart LR
    A["Fetch entry<br/>(open / fetch)"] --> B["Read metadata<br/>method, resolution,<br/>chains, ligands"]
    B --> C["Overview<br/>cartoon, colour by chain"]
    C --> D["Focus<br/>ligand + residues within r Å"]
    D --> E["Measure<br/>distances, H-bonds, contacts"]
    E --> F["Compare<br/>superpose a second model,<br/>colour by confidence"]
    F --> G["Record<br/>command file, image"]
```

## Core (L2)

### Selections: asking the atom table a question

ChimeraX addresses atoms hierarchically: `#1/A:12@CA` is model 1, chain A, residue 12, atom CA; `:HEM` selects residues by name, `@C*` atoms by name pattern, and built-in classes such as `ligand` and `protein` select by type. A **zone** adds a distance condition: `ligand :<5` means the ligand and every residue with an atom within 5 Å of it.[^chimerax] PyMOL builds named selections with a Boolean algebra: `select site, byres (polymer within 5 of lig)` takes the polymer atoms within 5 Å of the selection `lig` and extends them to whole residues.[^pymol]

### The ligand-site routine in two programs

Example entry: 1MBN, sperm whale myoglobin, the entry inspected in [[Protein Tertiary Structure]]: one chain with a heme group recorded as a HETATM ligand.[^rcsb][^wwpdb] PyMOL and ChimeraX cannot be run in this vault, so the commands are shown without their output.

| Step | ChimeraX | PyMOL |
|---|---|---|
| Fetch the entry from the PDB | `open 1mbn` | `fetch 1mbn` |
| Clean view, fold only | `hide atoms`, then `cartoon` | `hide everything`, then `show cartoon` |
| Colour each chain | `color bychain` | `util.cbc` |
| Ligand and residues within 5 Å | `show ligand :<5` | `select lig, organic`; `select site, byres (polymer within 5 of lig)`; `show sticks, lig or site` |
| Hydrogen bonds to the ligand | `hbonds ligand restrict protein reveal true` | `distance polar, lig, site, mode=2` |
| Close contacts | `contacts ligand restrict protein reveal true` | distances between chosen atoms with `distance` |
| Molecular surface | `surface` | `show surface` |
| Superpose model 2 on model 1 | `matchmaker #2 to #1` | `align mobile, target` |
| Save an image | `save site.png supersample 3` | `png site.png, dpi=300, ray=1` |

ChimeraX's `hbonds` finds hydrogen bonds from atom types and geometric criteria, and `contacts` and `clashes` list atom pairs that are close or overlapping.[^chimerax] Commands such as these, saved in a text file, replay the whole inspection.

### Chains, assemblies and what the file does not show

- **Asymmetric unit versus assembly.** The coordinate file of a crystal structure usually holds one asymmetric unit, which may or may not be the biological assembly; interfaces must be inspected on the assembly.[^rcsb] ChimeraX's `interfaces` draws a chain-chain network from interface surface areas.[^chimerax]
- **One picture, several conformations.** An atom modelled in more than one position carries alternate location indicators and partial occupancies;[^wwpdb] a viewer usually draws one of them.
- **Ligands are HETATM records**, separate from the polymer chains.[^wwpdb] A ligand found in the file is something the experiment saw, not necessarily the physiological partner.

### Contacts and thresholds

In biomolecules, the donor and acceptor of a hydrogen bond are N or O atoms about 0.30 nm apart.[^alberts] "Polar contact" lists use a cutoff a little above that (3.5 Å below), and "binding-site residues" use a zone radius (4 to 6 Å are common choices): every such list changes with its threshold (Exercise 2), so a figure legend must state it.

### Comparing two structures

Superposition moves one model onto the other and reports a [[Root-Mean-Square Deviation]] ([[Kabsch Algorithm]]). PyMOL's `align` first aligns the sequences, superposes, then runs refinement cycles that reject outlier pairs (by default 5 cycles with a 2.0 Å cutoff); the RMSD it prints is computed after that rejection, and `cycles=0` gives the RMSD over all aligned atoms. `super` is more robust when sequence similarity is low.[^pymol] Colour a predicted model by its confidence before reading its details.[^afdb]

## Advanced (L3)

- **The viewer as a data display.** Any per-atom or per-residue number can be mapped to colour: the B factor (isotropic displacement parameter, $B = 8\pi^2 U$, stored for each atom),[^wwpdb] a hydropathy score ([[Hydropathy Plot]]), conservation from a [[Multiple Sequence Alignment]], or the confidence of a predicted model.[^afdb] Colour scales must be stated, as for any plot.
- **From picture to number.** A visual impression ("the variant sits in the pocket") becomes a result only when recomputed with stated selections and thresholds: residues in a zone, distances, exposure ([[Solvent Accessible Surface Area]]), contacts ([[Contact Map]]). The Computational representation does this for a toy structure.
- **Validation overlays.** Backbone outliers ([[Ramachandran Plot]]) and low-confidence regions ([[Structure Model Quality Assessment]]) should be displayed before interpreting a site.

## Data produced

- **Images** (PNG) for figures, from a saved view.
- **Command files**, plain text: the reproducible protocol of the inspection.
- **Logs and measurements**: lists of hydrogen bonds and contacts with their distances, superposition RMSD with the number of atoms used.[^chimerax][^pymol]

## Analysis

The measurements feed downstream analyses: site residues for [[Molecular Docking]] and [[Virtual Screening]]; contacts for a [[Contact Map]]; superposition RMSD for model comparison; buried or exposed positions for variant interpretation ([[Missense Mutation]]).

## Mathematical representation

- **Structure**: a table of atoms $a$ with chain, residue $\rho(a)$, name, element and position $\mathbf{x}_a \in \mathbb{R}^3$ (Å) ([[PDB Format#Mathematical representation]]).
- **Selection**: a predicate $\varphi$ on rows, $S_\varphi = \{a : \varphi(a)\}$; selections combine with $\wedge, \vee, \neg$ as sets combine with $\cap, \cup$ and complement.
- **Zone** of radius $r$ around a ligand atom set $L$: the residues $\rho \not\ni L$ with $\min_{a \in \rho,\, l \in L} \lVert \mathbf{x}_a - \mathbf{x}_l \rVert < r$. Zones are nested: $r < r'$ implies $Z_r(L) \subseteq Z_{r'}(L)$.
- **Polar contact candidate**: a pair of N or O atoms $(a, b)$ with $\lVert \mathbf{x}_a - \mathbf{x}_b \rVert < \delta$; real hydrogen-bond criteria add hydrogen positions and angles.
- **View**: the camera applies a rigid motion $\mathbf{x} \mapsto R\mathbf{x} + \mathbf{t}$ ($R$ a rotation matrix, $\mathbf{t}$ a translation) and a projection to the screen. Rigid motions preserve distances, so zones and contacts are frame-independent; superposition, in contrast, changes the coordinates of one model.

## Computational representation

The viewer's zone and polar-contact queries, on an invented mini-structure parsed by fixed columns ([[PDB Format]]).

```python
import math

# Invented mini-structure: 6 residues of chain A and a ligand LIG (HETATM).
PDB = """\
ATOM      1  OG  SER A  10      -1.600   2.300   0.000  1.00 15.00           O
ATOM      2  OD1 ASP A  12       2.600   4.050   0.300  1.00 15.00           O
ATOM      3  CD1 LEU A  20       1.400  -1.000   3.770  1.00 15.00           C
ATOM      4  O   GLY A  25      -3.000  -3.400   0.500  1.00 15.00           O
ATOM      5  NZ  LYS A  30       0.000  -2.000  -2.750  1.00 15.00           N
ATOM      6  CZ  PHE A  40       6.000  -3.000   2.000  1.00 15.00           C
HETATM    7  O1  LIG A 301       0.000   0.000   0.000  1.00 15.00           O
HETATM    8  C1  LIG A 301       1.400   0.000   0.000  1.00 15.00           C
HETATM    9  N1  LIG A 301       2.100   1.200   0.000  1.00 15.00           N"""


def parse(text):
    """Fixed-column ATOM/HETATM parsing (see PDB Format)."""
    atoms = []
    for line in text.splitlines():
        if line[:6].strip() in ("ATOM", "HETATM"):
            atoms.append({"het": line[:6] == "HETATM", "name": line[12:16].strip(),
                          "resn": line[17:20], "chain": line[21], "resi": int(line[22:26]),
                          "xyz": (float(line[30:38]), float(line[38:46]), float(line[46:54])),
                          "element": line[76:78].strip()})
    return atoms


def residues_near(atoms, ligand, cutoff):
    """Residues with any atom within cutoff (Å) of any ligand atom: a viewer's zone."""
    lig = [a for a in atoms if a["resn"] == ligand]
    near = {}
    for a in atoms:
        if a["resn"] == ligand:
            continue
        d = min(math.dist(a["xyz"], b["xyz"]) for b in lig)
        if d < cutoff:
            key = (a["chain"], a["resi"], a["resn"])
            near[key] = min(d, near.get(key, d))
    return near


def polar_pairs(atoms, ligand, cutoff=3.5):
    """N/O pairs between ligand and protein closer than cutoff: H-bond candidates."""
    lig = [a for a in atoms if a["resn"] == ligand and a["element"] in ("N", "O")]
    rest = [a for a in atoms if a["resn"] != ligand and a["element"] in ("N", "O")]
    return [(p["name"], f'{r["resn"]}{r["resi"]}:{r["name"]}', round(math.dist(p["xyz"], r["xyz"]), 2))
            for p in lig for r in rest if math.dist(p["xyz"], r["xyz"]) < cutoff]


atoms = parse(PDB)
site = residues_near(atoms, "LIG", 5.0)
for key, d in sorted(site.items(), key=lambda kv: kv[1]):
    print(key, round(d, 2))
print(polar_pairs(atoms, "LIG"))
```

```text
('A', 10, 'SER') 2.8
('A', 12, 'ASP') 2.91
('A', 30, 'LYS') 3.4
('A', 20, 'LEU') 3.9
('A', 25, 'GLY') 4.56
[('O1', 'SER10:OG', 2.8), ('O1', 'LYS30:NZ', 3.4), ('N1', 'ASP12:OD1', 2.91)]
```

To replay the inspection, save the commands of the routine table in a text file and run it in the program; generating that file from code, with the zone radius and contact cutoff as parameters, keeps the figure and the numbers above in step.

## Worked example

> [!example] Which residues does the toy ligand touch?
> Coordinates in Å, from the invented structure above; the ligand atoms are O1 $(0, 0, 0)$, C1 $(1.4, 0, 0)$ and N1 $(2.1, 1.2, 0)$.
> 1. **Ser 10 OG** $(-1.6, 2.3, 0)$ to O1: $\sqrt{1.6^2 + 2.3^2} = \sqrt{7.85} = 2.80$ Å. Both are O: a polar contact, a likely hydrogen bond.
> 2. **Lys 30 NZ** $(0, -2, -2.75)$ to O1: $\sqrt{4 + 7.5625} = 3.40$ Å. Listed with a 3.5 Å cutoff, dropped with 3.2 Å.
> 3. **Gly 25 O** $(-3, -3.4, 0.5)$ to O1: $\sqrt{9 + 11.56 + 0.25} = 4.56$ Å. In the 5 Å zone, but not a polar contact.
> 4. **Phe 40 CZ** $(6, -3, 2)$ to its nearest ligand atom, C1: $\sqrt{4.6^2 + 3^2 + 2^2} = \sqrt{34.16} = 5.84$ Å. Outside a 5 Å site, inside a 6 Å one.
> 5. **Conclusion.** "The binding site" is three, four, five or six residues depending on the radius (Exercise 2); report the radius with the list.

## Limitations and biases

> [!warning] Pictures persuade
> A view is chosen: orientation, hidden atoms and colour scale can make any contact look close or any pocket look empty. Back every visual claim with a measured distance and its threshold.

> [!warning] The file is not the molecule
> Resolution, missing residues, alternate conformations and the asymmetric unit limit what a file can show;[^rcsb][^wwpdb] a low-confidence region of a predicted model should be treated as unknown, not interpreted.[^afdb]

## Common misconceptions

> [!warning] "The cartoon is the structure"
> A cartoon summarizes the backbone. Side chains, ligands, ions and alternate positions are hidden unless you show them, and helices and strands come from an assignment method that can differ from another.[^dssp]

> [!warning] "The RMSD printed after superposition uses all atoms"
> PyMOL's `align` reports the RMSD after rejecting outlier pairs, on fewer atoms than were aligned; `cycles=0` gives the all-atom value.[^pymol] Always quote the RMSD with the number of atoms ([[Root-Mean-Square Deviation]]).

## History and variants

UCSF ChimeraX succeeded UCSF Chimera, from the same UCSF resource; version 1.0 did not carry over every Chimera tool but added new capabilities and improved performance.[^chimerax] PyMOL is a command-driven alternative with Python scripting, documented command by command on its wiki.[^pymol] For a quick look, RCSB.org has a 3D viewer in each entry page and the AlphaFold Protein Structure Database a viewer coloured by confidence.[^rcsb][^afdb]

## Exercises

> [!question] Exercise 1 (L2)
> In ChimeraX, what does `show ligand :<5` display, and what changes with `:<8`? Is every residue shown with `:<5` also shown with `:<8`?

> [!success]- Solution
> The ligand and every residue having at least one atom within 5 Å of it (the zone $Z_5$).[^chimerax] With `:<8` more residues appear, never fewer: if the closest distance is below 5 Å it is below 8 Å, so $Z_5 \subseteq Z_8$ (Mathematical representation).

> [!question] Exercise 2 (L2, Python)
> Print the site of the toy ligand for cutoffs 3.5, 4, 5 and 6 Å. What should a figure legend say?

> [!success]- Solution
> ```python
> for cutoff in (3.5, 4.0, 5.0, 6.0):
>     print(cutoff, sorted(resi for _, resi, _ in residues_near(atoms, "LIG", cutoff)))
> ```
> ```text
> 3.5 [10, 12, 30]
> 4.0 [10, 12, 20, 30]
> 5.0 [10, 12, 20, 25, 30]
> 6.0 [10, 12, 20, 25, 30, 40]
> ```
> The site doubles between 3.5 and 6 Å. The legend must give the definition: "residues with any atom within 5 Å of the ligand".

> [!question] Exercise 3 (L3, Python)
> Apply a rotation about $z$ and a translation to every atom, recompute the 5 Å zone, and compare it with the original. What does this tell you about rotating a structure in a viewer, and how does superposition differ?

> [!success]- Solution
> ```python
> c, s = math.cos(0.7), math.sin(0.7)
> moved = [dict(a, xyz=(c * a["xyz"][0] - s * a["xyz"][1] + 10.0,
>                       s * a["xyz"][0] + c * a["xyz"][1] - 4.0,
>                       a["xyz"][2] + 2.5)) for a in atoms]
> same = {k: round(v, 6) for k, v in residues_near(moved, "LIG", 5.0).items()} == \
>        {k: round(v, 6) for k, v in site.items()}
> print(same, atoms[0]["xyz"], tuple(round(v, 3) for v in moved[0]["xyz"]))
> ```
> ```text
> True (-1.6, 2.3, 0.0) (7.295, -3.272, 2.5)
> ```
> Coordinates change, distances do not: a rigid motion preserves every distance, so zones and contacts are frame-independent. Turning a molecule on screen changes nothing measurable. Superposition moves one model relative to another, which changes the distances **between** the two models, the quantity RMSD measures ([[Kabsch Algorithm]]).

> [!question] Exercise 4 (L3)
> A collaborator asks whether a missense variant at residue 85 of a predicted model "disrupts the active site". Write the inspection plan as a list of checks, each with the representation or measurement it needs.

> [!success]- Solution
> 1. Confidence of residue 85 and its neighbourhood in the model (colour by confidence); if low, stop and say the region is unknown.[^afdb] 2. Is there an experimental structure, and what is its method, resolution and assembly?[^rcsb] 3. Burial: side chain in the core or at the surface ([[Solvent Accessible Surface Area]]). 4. Distance from residue 85 to known catalytic residues or ligands (zone, measured, threshold stated). 5. Polar contacts of the wild-type side chain that the substitution would lose. 6. Interfaces with other chains, inspected on the biological assembly. Each check is a command plus a number, not a screenshot.

## Mastery checklist

- [ ] 1 Recognized: I can name what cartoons, sticks, surfaces and zones show and why a viewer is the first step of structural analysis.
- [ ] 2 Understood: I can explain selections, zones and polar-contact cutoffs, and why measurements do not depend on the view.
- [ ] 3 Practiced: I can run the ligand-site routine in ChimeraX or PyMOL from a command file and recompute the site in Python.
- [ ] 4 Applied: I inspected a real entry and a predicted model of the same protein, with stated thresholds and confidence.
- [ ] 5 Explained: I can teach the traps: asymmetric unit, alternate locations, thresholds, pruned RMSD and low-confidence regions.

## References

[^chimerax]: [[UCSF ChimeraX]]: key publication (Pettersen 2021, *Protein Science*), and User Guide command index (`hbonds`, `contacts`, `clashes`, `interfaces`) and atom specification.
[^pymol]: [[PyMOL]], wiki pages for `align` (refinement cycles, defaults, RMSD after outlier rejection, `cycles=0`) and `super`; other commands cited at tool level.
[^rcsb]: [[RCSB Protein Data Bank]], entry pages (experimental method, resolution, chains and ligands; entry 1MBN) and 3D viewer; PDB-101 "Guide to Understanding PDB Data", page "Introduction to Biological Assemblies and the PDB Archive".
[^wwpdb]: [[Worldwide Protein Data Bank]], PDB format guide 3.3 (ATOM and HETATM records) and PDBx/mmCIF dictionary (`label_alt_id`, `occupancy`, `B_iso_or_equiv`).
[^afdb]: [[AlphaFold Protein Structure Database]], confidence colouring, Predicted Aligned Error viewer and 3D viewer.
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002): hydrogen bonds in biomolecules, donor and acceptor about 0.30 nm apart.
[^dssp]: [[Kabsch 1983 - Dictionary of Protein Secondary Structure]], *Biopolymers*.
