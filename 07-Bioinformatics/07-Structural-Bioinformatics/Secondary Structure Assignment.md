---
aliases:
  - DSSP
  - DSSP Algorithm
  - Kabsch-Sander Algorithm
  - Secondary Structure Annotation
  - Attribution de structure secondaire
tags:
  - type/algorithm
  - domain/bioinformatics
  - domain/chemistry
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Protein Secondary Structure]]"
  - "[[Hydrogen Bond]]"
  - "[[Peptide Bond]]"
  - "[[PDB Format]]"
  - "[[Ramachandran Plot]]"
related:
  - "[[Secondary Structure Prediction]]"
  - "[[Molecular Visualization]]"
  - "[[Contact Map]]"
  - "[[Protein Structure Classification]]"
  - "[[Structure Model Quality Assessment]]"
  - "[[Molecular Dynamics Simulation]]"
  - "[[RNA Secondary Structure]]"
projects: []
sources:
  - "[[Kabsch 1983 - Dictionary of Protein Secondary Structure]]"
  - "[[Jones 1999 - Protein Secondary Structure Prediction Based on Position-Specific Scoring Matrices]]"
---

# Secondary Structure Assignment

> [!abstract]
> Secondary structure assignment labels every residue of a 3D structure as helix, strand, turn or other by finding backbone hydrogen bonds in the coordinates and recognizing their patterns; DSSP, the standard method, defines the eight-letter states that the rest of the field uses.

## Problem

- **Input**: atomic coordinates of a protein backbone (N, Cα, C, O of each residue), from a [[PDB Format|PDB or mmCIF file]] or a model.
- **Output**: one state per residue: **H** α helix, **G** 3₁₀ helix, **I** π helix, **E** strand in a ladder, **B** isolated bridge, **T** hydrogen-bonded turn, **S** bend, or blank.[^dssp]
- **Biological use**: describing a structure (where its helices and sheets are), producing the reference labels on which [[Secondary Structure Prediction]] is trained and scored, colouring cartoons in [[Molecular Visualization]], and comparing models or frames of a simulation.

## Intuition

Helices and sheets were first assigned by eye, with inconsistent criteria. Kabsch and Sander made the assignment a reproducible pattern-recognition procedure: decide which backbone C=O and N–H groups are hydrogen-bonded, then read the secondary structure from the **pattern** of bonds, not from the angles.[^dssp] [[Protein Secondary Structure]] gives the patterns: a helix repeats bonds from residue $i$ to $i + n$ along the chain, and two strands are tied by bonds between residues far apart in sequence. DSSP calls the first kind of element a **turn** and the second a **bridge**; repeated turns make helices, repeated bridges make ladders and sheets.[^dssp]

## Mathematical formulation

**Hydrogen-bond energy.** DSSP models the backbone bond electrostatically, with partial charges $+q_1, -q_1$ on C and O and $-q_2, +q_2$ on N and H ($q_1 = 0.42e$, $q_2 = 0.20e$):[^dssp]

$$E = q_1 q_2 \, f \left( \frac{1}{r_{\mathrm{ON}}} + \frac{1}{r_{\mathrm{CH}}} - \frac{1}{r_{\mathrm{OH}}} - \frac{1}{r_{\mathrm{CN}}} \right), \qquad f = 332,$$

with $r_{\mathrm{AB}}$ the distance in Å between atom A of the acceptor C=O and atom B of the donor N–H, and $E$ in kcal/mol ($0.084 \times 332 = 27.888$). $\mathrm{Hbond}(i, j)$ holds when the C=O of residue $i$ and the N–H of residue $j$ have $E < -0.5$ kcal/mol.[^dssp] When the file gives no hydrogen positions, H is placed 1.0 Å from N, opposite to the C=O of the previous residue (the peptide plane is flat, so these bonds are antiparallel, [[Peptide Bond]]).

> [!tip] In plain words
> Opposite charges attract and lower the energy; like charges repel and raise it. The closer they are, the stronger the effect. The two positive terms are the repelling pairs, O with N and C with H. A negative total means that attraction wins.

**Patterns**, with $i, j$ residue indices:[^dssp]

| Pattern | Definition |
|---|---|
| $n$-turn at $i$ ($n = 3, 4, 5$) | $\mathrm{Hbond}(i, i + n)$ |
| minimal $n$-helix | $n$-turns at $i - 1$ and at $i$: residues $i, \dots, i + n - 1$ are helix (G, H or I for $n = 3, 4, 5$) |
| parallel bridge $(i, j)$ | $[\mathrm{Hbond}(i-1, j) \wedge \mathrm{Hbond}(j, i+1)] \vee [\mathrm{Hbond}(j-1, i) \wedge \mathrm{Hbond}(i, j+1)]$ |
| antiparallel bridge $(i, j)$ | $[\mathrm{Hbond}(i, j) \wedge \mathrm{Hbond}(j, i)] \vee [\mathrm{Hbond}(i-1, j+1) \wedge \mathrm{Hbond}(j-1, i+1)]$ |
| ladder | consecutive bridges of the same type; a sheet is a set of ladders sharing residues |
| bend at $i$ | angle between the virtual bonds $\mathrm{C}\alpha_{i-2} \to \mathrm{C}\alpha_i$ and $\mathrm{C}\alpha_i \to \mathrm{C}\alpha_{i+2}$ above 70° |

Residues in a ladder are E, residues of a bridge without a neighbouring bridge are B, residues $i+1, \dots, i+n-1$ inside an $n$-turn not otherwise assigned are T, and overlaps are resolved by priority $\mathrm{H} > \mathrm{B} > \mathrm{E} > \mathrm{G} > \mathrm{I} > \mathrm{T} > \mathrm{S}$.[^dssp]

**A consequence of the minimal-helix rule.** For an ideal α helix whose bonds run from C=O$(a)$ to N–H$(a + 4)$, ..., C=O$(b - 4)$ to N–H$(b)$, the 4-turns sit at $a, \dots, b - 4$ and the helix covers residues $a + 1$ to $b - 1$: the residue that donates the first C=O and the one that receives the last N–H are not labelled H.

## Algorithm

```text
DSSP(coordinates):
  place H on every N (except chain starts and Pro)
  for every pair (i, j), i != j and not adjacent: Hbond(i, j) = E(i, j) < -0.5 kcal/mol
  turns_n = { i : Hbond(i, i+n) }                       for n = 3, 4, 5
  helix_n = residues i .. i+n-1 for every i with i-1 and i in turns_n
  bridges = pairs (i, j), |i - j| >= 3, matching the parallel or antiparallel rule
  E = residues of bridges with a neighbouring bridge of the same type (ladders); B = the others
  T = residues inside turns; S = bends (C-alpha angle > 70 degrees)
  merge with priority H > B > E > G > I > T > S
```

```mermaid
flowchart LR
    X["backbone<br/>N, Cα, C, O"] --> P["place H"]
    P --> HB["H-bond energies<br/>E below −0.5 kcal/mol"]
    HB --> TU["n-turns<br/>(i → i+n)"]
    HB --> BR["bridges<br/>(parallel, antiparallel)"]
    TU --> HX["helices H, G, I<br/>turns T"]
    BR --> LD["ladders E<br/>isolated B"]
    X --> BE["bends S<br/>(Cα geometry)"]
    HX --> M["priority merge<br/>8 states"]
    LD --> M
    BE --> M
```

## Complexity

| | Time | Space |
|---|---|---|
| This implementation ($n$ residues) | $O(n^2)$ energies and bridge tests | $O(n + h)$, $h$ hydrogen bonds |
| With a distance cutoff and a spatial grid | $O(n)$ on average for the energies (each residue has a bounded number of neighbours in a compact protein), then $O(n + h)$ for patterns | $O(n + h)$ |

The energy evaluations dominate. Only pairs with close O and N can bond, so production tools test only nearby pairs: a grid of cubes a few Å wide gives each residue a constant number of candidates.

## Implementation

The script builds **invented** ideal backbones from (φ, ψ) with approximate bond geometry (no real PDB entry can be downloaded here; on a real file, read the backbone atoms from the `ATOM` records), computes Kabsch-Sander energies, and applies the patterns above. Simplification: no β-bulges (real DSSP lets ladders continue across small irregularities[^dssp]).

```python
import math

Vec = tuple[float, float, float]


def sub(a: Vec, b: Vec) -> Vec: return (a[0] - b[0], a[1] - b[1], a[2] - b[2])
def add(a: Vec, b: Vec) -> Vec: return (a[0] + b[0], a[1] + b[1], a[2] + b[2])
def scale(a: Vec, s: float) -> Vec: return (a[0] * s, a[1] * s, a[2] * s)
def dot(a: Vec, b: Vec) -> float: return a[0] * b[0] + a[1] * b[1] + a[2] * b[2]
def cross(a: Vec, b: Vec) -> Vec: return (a[1] * b[2] - a[2] * b[1], a[2] * b[0] - a[0] * b[2], a[0] * b[1] - a[1] * b[0])
def unit(a: Vec) -> Vec: return scale(a, 1 / math.sqrt(dot(a, a)))


def place(a: Vec, b: Vec, c: Vec, bond: float, ang: float, torsion: float) -> Vec:
    """Atom d bonded to c with |cd| = bond, angle bcd = ang, torsion abcd = torsion (degrees)."""
    bc = unit(sub(c, b))
    n = unit(cross(sub(b, a), bc))
    m = cross(n, bc)
    t, p = math.radians(ang), math.radians(torsion)
    d = (-bond * math.cos(t), bond * math.sin(t) * math.cos(p), bond * math.sin(t) * math.sin(p))
    return tuple(c[k] + d[0] * bc[k] + d[1] * m[k] + d[2] * n[k] for k in range(3))


def build(angles: list[tuple[float, float]]) -> list[dict[str, Vec]]:
    """Invented ideal backbone N, CA, C, O, H from one (phi, psi) per residue (approximate geometry)."""
    res = [{"N": (0.0, 1.43, 0.0), "CA": (0.0, 0.0, 0.0), "C": (1.52, 0.0, 0.0)}]
    for k in range(1, len(angles)):
        p = res[-1]
        N = place(p["N"], p["CA"], p["C"], 1.33, 116.0, angles[k - 1][1])
        p["O"] = place(N, p["CA"], p["C"], 1.23, 121.0, 180.0)           # C=O in the peptide plane
        CA = place(p["CA"], p["C"], N, 1.46, 122.0, 180.0)                 # trans peptide
        res.append({"N": N, "CA": CA, "C": place(p["C"], N, CA, 1.52, 111.0, angles[k][0]),
                    "H": add(N, unit(sub(p["C"], p["O"])))})               # N-H antiparallel to previous C=O
    last = res[-1]
    last["O"] = place(last["N"], last["CA"], last["C"], 1.23, 121.0, angles[-1][1] + 180.0)
    return res


def energy(acc: dict[str, Vec], don: dict[str, Vec]) -> float:
    """Kabsch-Sander electrostatic energy (kcal/mol) of C=O (acceptor) ... H-N (donor)."""
    if "H" not in don:                     # first residue of a chain (or Pro): no N-H
        return 0.0
    r = math.dist
    return 0.084 * 332 * (1 / r(acc["O"], don["N"]) + 1 / r(acc["C"], don["H"])
                          - 1 / r(acc["O"], don["H"]) - 1 / r(acc["C"], don["N"]))


helix = build([(-70, 150)] * 3 + [(-57, -47)] * 12 + [(-70, 150)] * 3)     # invented: coil, helix, coil
print({f"C=O(5) -> N-H({5 + k})": round(energy(helix[5], helix[5 + k]), 2) for k in (3, 4)})
```

```text
{'C=O(5) -> N-H(8)': 0.16, 'C=O(5) -> N-H(9)': -2.21}
```

In the α helix the $i \to i + 4$ pair is bonded (−2.21 kcal/mol, far below −0.5), the $i \to i + 3$ pair is not. The pattern stage:

```python
def bend(a: Vec, b: Vec, c: Vec) -> float:
    """Angle (degrees) between the virtual bonds a->b and b->c."""
    u, w = sub(b, a), sub(c, b)
    return math.degrees(math.acos(max(-1.0, min(1.0, dot(u, w) / math.sqrt(dot(u, u) * dot(w, w))))))


def dssp(chains: list[list[dict[str, Vec]]], cutoff: float = -0.5) -> str:
    """Simplified DSSP: H, G, I, E, B, T, S or blank per residue; chains separated by '/'. No bulges."""
    res = [r for ch in chains for r in ch]
    cid = [k for k, ch in enumerate(chains) for _ in ch]
    n = len(res)

    def same(*idx: int) -> bool:          # all indices exist and lie in one chain
        return all(0 <= x < n for x in idx) and len({cid[x] for x in idx}) == 1

    hb = {(i, j) for i in range(n) for j in range(n)                       # C=O(i) -> N-H(j)
          if (cid[i] != cid[j] or abs(i - j) > 1) and energy(res[i], res[j]) < cutoff}
    layer = {"S": {i for i in range(n) if same(i - 2, i + 2)
                   and bend(res[i - 2]["CA"], res[i]["CA"], res[i + 2]["CA"]) > 70}}
    turns = {k: {i for i in range(n) if same(i, i + k) and (i, i + k) in hb} for k in (3, 4, 5)}
    layer["T"] = {i + d for k in turns for i in turns[k] for d in range(1, k)}
    for k, code in ((3, "G"), (4, "H"), (5, "I")):                          # minimal helix: turns at i-1 and i
        layer[code] = {i + d for i in turns[k] if i - 1 in turns[k] for d in range(k)}
    bridges = set()
    for i in range(n):
        for j in range(n):
            if same(i, j) and abs(i - j) < 3:
                continue
            inner = same(i - 1, i, i + 1) and same(j - 1, j, j + 1)
            if ((i, j) in hb and (j, i) in hb) or (inner and (i - 1, j + 1) in hb and (j - 1, i + 1) in hb):
                bridges.add((i, j, -1))                                     # antiparallel: partner runs backwards
            if inner and (((i - 1, j) in hb and (j, i + 1) in hb) or ((j - 1, i) in hb and (i, j + 1) in hb)):
                bridges.add((i, j, +1))                                     # parallel
    layer["E"] = {i for i, j, s in bridges if (i + 1, j + s, s) in bridges or (i - 1, j - s, s) in bridges}
    layer["B"] = {i for i, j, s in bridges} - layer["E"]
    ss = [" "] * n
    for code in "STIGEBH":                 # paint from lowest to highest priority: H > B > E > G > I > T > S
        for i in layer[code]:
            ss[i] = code
    return "/".join("".join(ss[i] for i in range(n) if cid[i] == k) for k in range(len(chains)))


print(repr(dssp([helix])))

# Invented two-strand antiparallel sheet: strand B is strand A turned 180 deg about the sheet normal, 4.8 A away
A = build([(-139, 135)] * 7)
axis = unit(sub(A[-1]["CA"], A[0]["CA"]))
co = sub(A[3]["O"], A[3]["C"])
side = unit(sub(co, scale(axis, dot(co, axis))))                          # in-sheet direction of the C=O groups
normal, centre = cross(axis, side), scale(tuple(map(sum, zip(*(r["CA"] for r in A)))), 1 / 7)


def turn180(p: Vec) -> Vec:
    d = sub(p, centre)
    return add(add(centre, sub(scale(normal, 2 * dot(d, normal)), d)), scale(side, 4.8))


B = [{atom: turn180(p) for atom, p in r.items()} for r in A]
print(repr(dssp([A, B])))
```

```text
'   HHHHHHHHHHHHS  '
' EEEEE / EEEEE '
```

The 12 residues built with helical angles (positions 3 to 14, 0-based) are all H: the C=O of residue 2 lies in the peptide plane attached to residue 3, so only helical angles separate it from residue 6, and it already bonds there. The bend after the helix is S. In the sheet, the two strands are paired over five residues each; the end residues have no bridge.

## Worked example

> [!example] Assigning states from a list of hydrogen bonds (invented, 24 residues, numbered from 1)
> Bonds, written C=O → N–H: 2→6, 3→7, 4→8, 5→9, 6→10; 12→19 and 19→12; 14→17 and 17→14; 1→22 and 22→1.
> 1. **Turns.** 4-turns at 2, 3, 4, 5, 6; one 3-turn at 14 (14→17).
> 2. **Helix.** Consecutive 4-turns at (2, 3), (3, 4), (4, 5), (5, 6) give minimal helices starting at 3, 4, 5, 6, covering residues 3 to 9: **H** at 3-9. Residue 2 (first C=O) and residue 10 (last N–H) stay outside.
> 3. **Bridges.** (12, 19) is antiparallel (12→19 and 19→12); so is (14, 17). (13, 18) is antiparallel by the second rule: Hbond(12, 19) and Hbond(17, 14). Three consecutive antiparallel bridges, $i + j = 31$: a ladder, **E** at 12-14 and 17-19, a hairpin.
> 4. **Turn of the hairpin.** The 3-turn at 14 marks 15 and 16 as **T**.
> 5. **Isolated bridge.** (1, 22) has no neighbouring bridge: **B** at 1 and 22.
>
> ```text
> position  ....+....1....+....2....
> DSSP      B-HHHHHHH--EEETTEEE--B--      (- = blank)
> ```
> Checked with the same rules on this list of bonds in code.

## Limitations

> [!warning] What the assignment assumes
> - **Complete backbone.** The energy needs N, C and O (H is placed from them); Cα-only traces (coarse models) cannot be processed, except for bends, the only state computed from Cα alone. A missing residue cuts the chain and breaks turns and bridges.
> - **A hard threshold on a model energy.** Bonds near −0.5 kcal/mol flip with small coordinate changes, so the ends of helices and strands vary between models of one NMR ensemble, between frames of a [[Molecular Dynamics Simulation]], or between a crystal structure and a predicted model.
> - **States are definitions, not measurements.** A helix one residue shorter than in the author's annotation or in a viewer's cartoon is not an error: each program has its own rules.

## Variants and successors

- **DSSP versions.** The program and its databank are maintained by later groups; implementations differ in details, so record which one produced an assignment.[^dssp]
- **Three states for prediction.** Predictors use H, E and C. The reduction is a convention (common choice: H, G, I → H; E, B → E; rest → C), and it changes the scores: PSIPRED's reported accuracy ranges from 76.5 % to 78.3 % depending on the definition of observed secondary structure.[^jones]
- **Geometric criteria.** Simple distance-and-angle tests, like the one in [[Protein Secondary Structure#Computational representation]], find the same bonds in ideal structures; the electrostatic energy is a smooth score that also ranks borderline cases.

## Advanced (L3)

**The cutoff is a modelling choice.** Lowering the threshold to −2.5 kcal/mol removes the −2.21 kcal/mol helix bonds of the invented helix: its residues fall back to S, because helical Cα traces bend by more than 70° every two residues (Exercise 5). A state string is therefore a function of the coordinates **and** of parameters; compare assignments only when produced by the same program and settings.

**Labels for learning.** The DSSP strings of solved structures are the training targets and the test truth of [[Secondary Structure Prediction]]. Everything that shifts the labels (8 → 3 reduction, version, handling of bulges and chain breaks) shifts reported accuracies,[^jones] which is why benchmark papers state their assignment procedure.

**Hydrogen bonds as a graph.** The set of bonds is a directed graph on residues. Helices are runs of edges of span $n$, ladders are pairs of edges between distant residues, and sheets are connected components of ladders: the same objects that a [[Contact Map]] shows as bands parallel and perpendicular to the diagonal. RNA has its own version of the problem: base pairs read from coordinates are written as a dot-bracket string ([[RNA Secondary Structure]]).

## Exercises

> [!question] Exercise 1 (L2)
> A chain has 4-turns at residues 30 to 41 and none elsewhere. Which residues are H? How many backbone hydrogen bonds does this helix contain?

> [!success]- Solution
> Minimal helices start at 31 (turns at 30 and 31) up to 41 (turns at 40 and 41), each covering 4 residues, so H runs from 31 to $41 + 3 = 44$: 14 residues. The bonds are C=O(30) → N–H(34) up to C=O(41) → N–H(45): 12 bonds. Residues 30 and 45 take part in bonds but are not H.

> [!question] Exercise 2 (L2)
> Classify each bridge as parallel or antiparallel, with Hbond(i, j) meaning C=O of $i$ to N–H of $j$: (a) Hbond(20, 50) and Hbond(50, 20); (b) Hbond(19, 50) and Hbond(50, 21); (c) Hbond(19, 51) and Hbond(49, 21). Which residues form each bridge?

> [!success]- Solution
> (a) Antiparallel bridge (20, 50), first rule. (b) Parallel bridge (20, 50): $\mathrm{Hbond}(i-1, j) \wedge \mathrm{Hbond}(j, i+1)$ with $i = 20$, $j = 50$. (c) Antiparallel bridge (20, 50) by the second rule: $\mathrm{Hbond}(i-1, j+1) \wedge \mathrm{Hbond}(j-1, i+1)$. In (c) residues 20 and 50 make no bond themselves: in an antiparallel ladder every second pair is bonded, and DSSP still counts the pair in between as a bridge.[^dssp]

> [!question] Exercise 3 (L2)
> In a linear N–H···O=C arrangement, N–H = 1.0 Å, H···O = 1.9 Å and C=O = 1.23 Å. Compute the DSSP energy and decide whether it is a hydrogen bond.

> [!success]- Solution
> Distances: $r_{\mathrm{OH}} = 1.9$, $r_{\mathrm{ON}} = 2.9$, $r_{\mathrm{CH}} = 3.13$, $r_{\mathrm{CN}} = 4.13$ Å. $E = 27.888\,(1/2.9 + 1/3.13 - 1/1.9 - 1/4.13) = 27.888 \times (-0.1041) \approx -2.9$ kcal/mol, well below −0.5: a hydrogen bond.
> ```python
> print(round(0.084 * 332 * (1 / 2.9 + 1 / 3.13 - 1 / 1.9 - 1 / 4.13), 2))   # -2.9
> ```

> [!question] Exercise 4 (L3, Python)
> With `build`, `energy` and `dssp`, build 14-residue helices with (φ, ψ) = (−57°, −47°), (−49°, −26°) and (−55°, −70°) (invented toy values). Report the energies of the C=O of residue 5 with the N–H of residues 8, 9 and 10, and the assignment of each helix.

> [!success]- Solution
> ```python
> for name, (phi, psi) in {"alpha": (-57, -47), "tighter": (-49, -26), "wider": (-55, -70)}.items():
>     coil = build([(phi, psi)] * 14)
>     print(f"{name:8}", [round(energy(coil[5], coil[5 + k]), 2) for k in (3, 4, 5)], repr(dssp([coil])))
> ```
> ```text
> alpha    [0.16, -2.21, -0.16] ' HHHHHHHHHHHH '
> tighter  [-2.96, -0.15, -0.11] ' GGGGGGGGGGGG '
> wider    [0.47, 0.05, -3.15] ' IIIIIIIIIIII '
> ```
> Each helix has bonds of a single span, $i \to i + 4$, $i + 3$ and $i + 5$, and DSSP names them H, G and I. In all three, the first and last residues are not helix, as the minimal-helix rule requires.

> [!question] Exercise 5 (L3, Python)
> Run `dssp` on `helix` and on the sheet `[A, B]` with cutoffs −0.5, −2.0 and −2.5 kcal/mol. Explain the result and what it says about comparing assignments.

> [!success]- Solution
> ```python
> for c in (-0.5, -2.0, -2.5):
>     print(c, repr(dssp([helix], cutoff=c)), repr(dssp([A, B], cutoff=c)))
> ```
> ```text
> -0.5 '   HHHHHHHHHHHHS  ' ' EEEEE / EEEEE '
> -2.0 '   HHHHHHHHHHHHS  ' ' EEEEE / EEEEE '
> -2.5 '   SSSSSSSSSSSSS  ' ' EEEEE / EEEEE '
> ```
> The helix bonds (−2.21 kcal/mol) vanish at −2.5, and the helix residues become bends, the lowest-priority state; the sheet bonds of this invented geometry are stronger and survive. Ideal geometries hide the problem; in real structures energies spread around the cutoff, so assignments with different parameters or programs must not be mixed.

> [!question] Exercise 6 (L3)
> A predictor is scored at 78 % Q3 against DSSP labels reduced with H, G, I → H; a second paper reduces only H → H and E → E, everything else to C, and reports 80 % for another predictor. Can you conclude that the second predictor is better?

> [!success]- Solution
> No. The two papers score against different truths: moving G and I to coil, and B to coil, changes which residues count as helix and strand, and PSIPRED alone spans 76.5 % to 78.3 % depending on such definitions.[^jones] Compare predictors on the same test proteins, with the same assignment program, version and reduction ([[Secondary Structure Prediction]]).

## Mastery checklist

- [ ] 1 Recognized: I can name the eight DSSP states and say that they come from hydrogen-bond patterns in coordinates.
- [ ] 2 Understood: I can compute the Kabsch-Sander energy, apply the turn, minimal-helix, bridge and ladder rules by hand and explain the priority order.
- [ ] 3 Practiced: I implemented a simplified DSSP and checked it on ideal helices and sheets, including the cutoff experiment.
- [ ] 4 Applied: I ran a DSSP implementation on a real PDB entry and its predicted model, and compared the states with the cartoon in a viewer.
- [ ] 5 Explained: I can teach why assignments are definitions, how parameters and the 8 → 3 reduction shift prediction scores, and what the method cannot process.

## References

[^dssp]: [[Kabsch 1983 - Dictionary of Protein Secondary Structure]], Kabsch W, Sander C, *Biopolymers* 22:2577-2637: electrostatic hydrogen-bond energy (charges 0.42e and 0.20e, factor 332, threshold −0.5 kcal/mol), turns, minimal helices, bridges, ladders and sheets, bends, the eight states and their priority.
[^jones]: [[Jones 1999 - Protein Secondary Structure Prediction Based on Position-Specific Scoring Matrices]], Jones DT, *Journal of Molecular Biology* 292:195-202: average Q3 of 76.5 % to 78.3 % depending on the definition of observed secondary structure.
