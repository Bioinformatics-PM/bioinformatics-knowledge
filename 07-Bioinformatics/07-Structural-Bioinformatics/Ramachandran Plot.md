---
aliases:
  - Ramachandran Diagram
  - Ramachandran Map
  - Phi-Psi Plot
  - φ-ψ plot
  - Diagramme de Ramachandran
tags:
  - type/concept
  - domain/bioinformatics
  - domain/chemistry
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Peptide Bond]]"
  - "[[Protein Structure]]"
  - "[[Protein Secondary Structure]]"
  - "[[Amino Acid]]"
  - "[[PDB Format]]"
  - "[[Vector]]"
related:
  - "[[Secondary Structure Assignment]]"
  - "[[Secondary Structure Prediction]]"
  - "[[Molecular Visualization]]"
  - "[[Root-Mean-Square Deviation]]"
  - "[[Kabsch Algorithm]]"
  - "[[Structure Model Quality Assessment]]"
  - "[[X-ray Crystallography]]"
  - "[[Force Field]]"
  - "[[Ab Initio Protein Structure Prediction]]"
  - "[[Missense Mutation]]"
projects: []
sources:
  - "[[Biochemistry (Berg)]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[Ramachandran 1963 - Stereochemistry of Polypeptide Chain Configurations]]"
  - "[[Lovell 2003 - Structure Validation by C-alpha Geometry]]"
  - "[[AlphaFold Protein Structure Database]]"
  - "[[Biopython]]"
---

# Ramachandran Plot

> [!abstract]
> A Ramachandran plot places every residue of a protein at the point given by its two backbone angles φ and ψ; because steric clashes forbid most of the plane, real residues crowd into a few regions (helix, strand), and residues far from them point to strain or to modelling errors.

## Definition

The **Ramachandran plot** is the scatter of the backbone torsion angles (φ, ψ) of the residues of a protein, each angle on its own axis from −180° to +180°. Most combinations are excluded by steric clashes between atoms of the backbone and the side chain, so the points fall into a few allowed regions.[^berg][^rama63] The map comes from the stereochemical analysis of Ramachandran, Ramakrishnan and Sasisekharan (1963);[^rama63] today its regions are drawn from the observed angles of high-quality structures.[^lovell]

## Why it matters

- **Validating experimental structures.** Validation reports classify each residue as favored, allowed or outlier from its (φ, ψ); MolProbity uses the contours of Lovell and colleagues, separately for general residues, Gly, Pro and pre-Pro.[^lovell] Read this section of the report before trusting the local details of an entry of the [[RCSB Protein Data Bank]].
- **Checking predicted and built models.** The same check applies to homology models and to predicted models such as those of the [[AlphaFold Protein Structure Database]], which come with their own per-residue confidence.[^afdb] Good stereochemistry is necessary but not sufficient: a model can have a clean plot and a wrong fold ([[Structure Model Quality Assessment]]).
- **Reading secondary structure at a glance.** Helices and strands form separate clusters, so the plot summarizes the composition of a structure before any [[Secondary Structure Assignment]].
- **Variant interpretation.** Glycine has the most permissive plot;[^lovell] a [[Missense Mutation]] that replaces a Gly sitting at positive φ forces a non-Gly residue into a region it rarely occupies, a structural argument for a damaging effect.
- **Modelling in torsion space.** Two angles per residue describe the backbone far more compactly than three coordinates per atom, which is how fragment-based methods move a chain ([[Ab Initio Protein Structure Prediction]]).

## Core (L2)

### Two angles per residue

The [[Peptide Bond|peptide unit]] is planar (ω near 180°), so each residue has two free backbone torsions: **φ** about the N–Cα bond and **ψ** about the Cα–C bond.[^berg] φ of residue $i$ needs the C of residue $i - 1$, and ψ needs the N of residue $i + 1$: the first residue of a chain has no φ and the last has no ψ. The torsion formula is the one of [[Peptide Bond#Mathematical representation]].

### The main regions

![[ramachandran-plot-regions.svg]]

| Region | Typical (φ, ψ) | Where it occurs |
|---|---|---|
| αR (right-handed helix) | (−57°, −47°)[^lehninger] | residues of α helices |
| β, antiparallel sheet | (−139°, +135°)[^lehninger] | upper-left quadrant, broad |
| β, parallel sheet | (−119°, +113°)[^lehninger] | upper-left quadrant |
| αL (left-handed helix) | mirror of αR, about (+57°, +47°) | mostly glycine (see below) |

Three regularities organize the plot:

1. **Most of the plane is empty.** For most (φ, ψ) pairs some backbone or Cβ atoms would overlap.[^berg][^rama63] This is why proteins have only a few regular backbone structures ([[Protein Secondary Structure]]).
2. **Left is crowded, right is sparse.** For L-amino acids, the right-handed helix has fewer clashes between side chain and backbone than its left-handed mirror,[^berg] so positive φ is rare except for glycine.
3. **The axes wrap around.** −180° and +180° are the same angle: the plot is the surface of a torus cut open. A β cluster at the top edge continues at the bottom edge (the thin strip in the figure).

### Glycine and proline

- **Glycine** has only a hydrogen as side chain. Its allowed regions are wider than those of other residues,[^lovell] and since Gly is not chiral, the mirror image $(-\varphi, -\psi)$ of an allowed Gly conformation is allowed too: its plot is nearly symmetric through the origin. Positive-φ residues in a structure are usually glycines.
- **Proline** closes its side chain onto its own backbone nitrogen, a rigid ring.[^berg] Rotation about N–Cα, φ, is therefore confined to a narrow range. The residue **before** a proline is also constrained, so validation programs give Gly, Pro and pre-Pro their own plots.[^lovell]

### Using the plot to validate a model

1. Compute (φ, ψ) for every residue with both neighbours (Computational representation).
2. Compare each point with the contours **for its residue class** (general, Gly, Pro, pre-Pro).[^lovell]
3. Report the fractions favored, allowed and outlier. MolProbity draws its favored contour at the 98 % level of the reference data,[^lovell] so a good structure should have about 98 % of its residues favored and very few outliers.
4. **Inspect every outlier**, in the structure and, for an experimental model, in the density map: it is either an error (wrong peptide orientation, misbuilt loop) or a genuine strained residue, often at a functional site.

## Advanced (L3)

**From steric map to empirical contours.** The 1963 map asked which conformations are physically possible.[^rama63] Lovell and colleagues asked which ones well-determined structures actually adopt: 81,234 residues (not Gly, Pro or pre-Pro) with B-factor below 30 from 500 high-resolution proteins, smoothed into contours with sharp boundaries that separate empty areas from areas allowed but disfavored.[^lovell] Filtering on the B-factor (atomic displacement, see [[PDB Format]]) removes poorly determined residues that would blur the contours. The empirical approach also corrected the steric one: the γ-turn conformation near (+75°, −60°), counted as forbidden by common validation programs, occurs in well-ordered parts of good structures.[^lovell]

**A check stops being independent when it is optimized.** If refinement, homology modelling or a predictor restrains (φ, ψ) toward the favored regions, a clean plot only shows the restraint worked. The informative checks are then those not used during modelling: agreement with the experimental data, other geometric criteria such as the Cβ deviation, which detects incompatibilities between side chain and backbone,[^lovell] and for predicted models their confidence measures ([[Structure Model Quality Assessment]]).

**Handedness test.** Mirroring a structure changes the sign of every torsion: helices jump from αR to αL and strands from the upper-left to the lower-right quadrant (Exercise 6). A plot with most points at positive φ reveals a mirrored model (a sign error in a coordinate transformation, or the wrong enantiomer in a model built from distances alone, [[Contact Map]]).

**Angles as features.** When angles are fed to or predicted by a learning model, encoding each one as (sin, cos) removes the ±180° discontinuity: ψ = 179° and ψ = −179° become nearly identical features, as they should (Mathematical representation).

## Mathematical representation

- **Torsion angle** of four points $p_0, p_1, p_2, p_3$: with $\hat b = (p_2 - p_1)/\lVert p_2 - p_1 \rVert$ and $v$, $w$ the components of $p_0 - p_1$ and $p_3 - p_2$ perpendicular to $\hat b$,
$$\tau(p_0, p_1, p_2, p_3) = \operatorname{atan2}\big((\hat b \times v) \cdot w,\; v \cdot w\big) \in (-180°, 180°].$$
  > [!tip] In plain words
  > Look along the middle bond, as along an arrow, and measure the angle between the first and last bonds seen from there: 0° when they point the same way, 180° when they point in opposite directions. The sign gives the direction of the turn.
- **Backbone angles** of residue $i$: $\varphi_i = \tau(\mathrm{C}_{i-1}, \mathrm{N}_i, \mathrm{C}\alpha_i, \mathrm{C}_i)$ and $\psi_i = \tau(\mathrm{N}_i, \mathrm{C}\alpha_i, \mathrm{C}_i, \mathrm{N}_{i+1})$. A chain of $n$ residues gives $n - 2$ complete points.
- **The plot is a torus** $T^2 = S^1 \times S^1$. The signed difference of two angles is $\Delta(a, b) = \big((a - b + 180°) \bmod 360°\big) - 180°$, and the distance between two residues is $d = \sqrt{\Delta(\varphi, \varphi')^2 + \Delta(\psi, \psi')^2}$. Euclidean distance on the cut-open square overestimates it near the edges.
- **Circular mean** of angles $\theta_1, \dots, \theta_n$: $\bar\theta = \operatorname{atan2}\left(\sum_k \sin\theta_k, \sum_k \cos\theta_k\right)$. The arithmetic mean of 178° and −176° is 1°, the opposite of the true mean, 180°.
- **Region fractions.** For a region $R$ and residues with angles $x_1, \dots, x_m$: $f_R = \frac{1}{m}\sum_{k} \mathbb{1}[x_k \in R]$. With a favored contour enclosing 98 % of reference residues, a structure that resembles the reference set has an expected $f_{\text{favored}} \approx 0.98$, and $m(1 - f_{\text{favored}})$ residues outside is the number to compare with.
- **Internal coordinates.** Torsions depend only on relative atom positions, so they are unchanged by any rotation or translation: comparing the (φ, ψ) of two models needs no superposition, unlike [[Root-Mean-Square Deviation]] after the [[Kabsch Algorithm]].
- **Mirror symmetry.** Reflection $x \mapsto -x$ maps every torsion $\tau$ to $-\tau$, so $(\varphi, \psi) \mapsto (-\varphi, -\psi)$: a point reflection through the origin of the plot.

## Computational representation

With a real entry, the N, Cα and C coordinates come from the `ATOM` records ([[PDB Format]]); RCSB downloads are not reachable from this environment, so the script builds an **invented** 13-residue backbone from chosen angles with approximate ideal bond lengths and angles, then measures (φ, ψ) back from the coordinates, as it would on a real file.

```python
import math

Vec = tuple[float, float, float]


def sub(a: Vec, b: Vec) -> Vec: return (a[0] - b[0], a[1] - b[1], a[2] - b[2])
def dot(a: Vec, b: Vec) -> float: return a[0] * b[0] + a[1] * b[1] + a[2] * b[2]
def cross(a: Vec, b: Vec) -> Vec: return (a[1] * b[2] - a[2] * b[1], a[2] * b[0] - a[0] * b[2], a[0] * b[1] - a[1] * b[0])
def unit(a: Vec) -> Vec: n = math.sqrt(dot(a, a)); return (a[0] / n, a[1] / n, a[2] / n)


def dihedral(p0: Vec, p1: Vec, p2: Vec, p3: Vec) -> float:
    """Torsion angle p0-p1-p2-p3 in degrees, in (-180, 180] (IUPAC sign convention)."""
    b = unit(sub(p2, p1))
    v, w = sub(p0, p1), sub(p3, p2)
    v = sub(v, tuple(dot(v, b) * x for x in b))      # components perpendicular to the p1-p2 bond
    w = sub(w, tuple(dot(w, b) * x for x in b))
    return math.degrees(math.atan2(dot(cross(b, v), w), dot(v, w)))


def phi_psi(chain: list[dict[str, Vec]]) -> list[tuple[float | None, float | None]]:
    """(phi, psi) of every residue of one chain of N, CA, C atoms; None at the termini."""
    out = []
    for i, r in enumerate(chain):
        phi = dihedral(chain[i - 1]["C"], r["N"], r["CA"], r["C"]) if i > 0 else None
        psi = dihedral(r["N"], r["CA"], r["C"], chain[i + 1]["N"]) if i + 1 < len(chain) else None
        out.append((phi, psi))
    return out


def place(a: Vec, b: Vec, c: Vec, bond: float, ang: float, torsion: float) -> Vec:
    """Atom d bonded to c with |cd| = bond, angle bcd = ang and torsion abcd = torsion (degrees)."""
    bc = unit(sub(c, b))
    n = unit(cross(sub(b, a), bc))
    m = cross(n, bc)
    t, p = math.radians(ang), math.radians(torsion)
    d = (-bond * math.cos(t), bond * math.sin(t) * math.cos(p), bond * math.sin(t) * math.sin(p))
    return tuple(c[k] + d[0] * bc[k] + d[1] * m[k] + d[2] * n[k] for k in range(3))


def build_chain(angles: list[tuple[float, float]], omega: float = 180.0) -> list[dict[str, Vec]]:
    """Invented ideal backbone (N, CA, C) from one (phi, psi) per residue; approximate bond geometry."""
    chain = [{"N": (0.0, 1.43, 0.0), "CA": (0.0, 0.0, 0.0), "C": (1.52, 0.0, 0.0)}]
    for k in range(1, len(angles)):
        p = chain[-1]
        N = place(p["N"], p["CA"], p["C"], 1.33, 116.0, angles[k - 1][1])    # sets psi of k-1
        CA = place(p["CA"], p["C"], N, 1.46, 122.0, omega)
        C = place(p["C"], N, CA, 1.52, 111.0, angles[k][0])                   # sets phi of k
        chain.append({"N": N, "CA": CA, "C": C})
    return chain


SEQ = "SAEELLKGVTVKA"                       # invented peptide, one (phi, psi) target per residue
TARGET = [(-70, 150), (-60, -45), (-62, -40), (-58, -47), (-65, -38), (-63, -42), (-90, 0),
          (75, 20), (-120, 130), (-139, 135), (-125, 140), (60, -120), (-80, 160)]
chain = build_chain(TARGET)
angles = phi_psi(chain)
print(" #  aa    phi     psi")
for i, (aa, (phi, psi)) in enumerate(zip(SEQ, angles), start=1):
    print(f"{i:2d}  {aa}  " + "  ".join("    --" if x is None else f"{x:6.1f}" for x in (phi, psi)))
```

```text
 #  aa    phi     psi
 1  S      --   150.0
 2  A   -60.0   -45.0
 3  E   -62.0   -40.0
 4  E   -58.0   -47.0
 5  L   -65.0   -38.0
 6  L   -63.0   -42.0
 7  K   -90.0     0.0
 8  G    75.0    20.0
 9  V  -120.0   130.0
10  T  -139.0   135.0
11  V  -125.0   140.0
12  K    60.0  -120.0
13  A   -80.0      --
```

The angles come back exactly, which validates `dihedral` and the bookkeeping of which atoms belong to which angle. The second part classifies points with a deliberately crude rule (nearest typical value within 50° on the torus, invented for teaching; validation tools use empirical contours[^lovell]) and shows why angles need circular arithmetic.

```python
TYPICAL = {"alpha-R": (-57, -47), "beta (anti)": (-139, 135), "beta (par)": (-119, 113), "alpha-L": (57, 47)}


def ang_diff(a: float, b: float) -> float:
    """Signed difference a - b on the circle, in [-180, 180)."""
    return (a - b + 180) % 360 - 180


def torus_dist(p: tuple[float, float], q: tuple[float, float]) -> float:
    return math.hypot(ang_diff(p[0], q[0]), ang_diff(p[1], q[1]))


def nearest_region(phi: float, psi: float, cutoff: float = 50.0) -> str:
    """Teaching classifier: closest typical value within cutoff degrees, else 'outside'."""
    name, d = min(((n, torus_dist((phi, psi), c)) for n, c in TYPICAL.items()), key=lambda t: t[1])
    return name if d <= cutoff else "outside"


def circular_mean(degrees: list[float]) -> float:
    s = sum(math.sin(math.radians(x)) for x in degrees)
    c = sum(math.cos(math.radians(x)) for x in degrees)
    return math.degrees(math.atan2(s, c))


print([f"{aa}{i} {nearest_region(phi, psi)}" for i, (aa, (phi, psi)) in enumerate(zip(SEQ, angles), start=1)
       if phi is not None and psi is not None])
psis = [178.0, -176.0, 175.0]
print("arithmetic mean", round(sum(psis) / 3, 1), " circular mean", round(circular_mean(psis), 1))
print("difference 178 vs -176:", ang_diff(178, -176))
```

```text
['A2 alpha-R', 'E3 alpha-R', 'E4 alpha-R', 'L5 alpha-R', 'L6 alpha-R', 'K7 outside', 'G8 alpha-L', 'V9 beta (par)', 'T10 beta (anti)', 'V11 beta (anti)', 'K12 outside']
arithmetic mean 59.0  circular mean 179.0
difference 178 vs -176: -6
```

Three ψ values near ±180° average arithmetically to 59°, a helix-like value none of them has; the circular mean, 179°, is right. Libraries do the same job: Biopython's `Bio.PDB` module parses structures and its `Polypeptide.get_phi_psi_list` returns φ and ψ per residue;[^biopython] validation tools add the contour lookup.

## Worked example

> [!example] Reading the plot of the invented peptide
> 1. **Clusters.** A2 to L6 sit around (−62°, −42°), five consecutive residues in the αR region: a helix of at least five residues. V9 to V11 sit in the upper-left quadrant: an extended segment, a candidate β strand if a partner strand exists ([[Secondary Structure Assignment]] decides from hydrogen bonds, not from angles).
> 2. **G8 at (+75°, +20°).** Positive φ, in the αL region. For a glycine this is ordinary; for any other residue it would be suspicious. Its neighbour K7 closes the helix.
> 3. **K7 at (−90°, 0°).** "Outside" for the crude 50° rule, yet only 57° from the αR typical value, between the helix and strand regions. The verdict depends on the contours, not on distance to a single typical point: this is why validation uses density contours from real structures.[^lovell]
> 4. **K12 at (+60°, −120°).** A non-Gly residue in the lower-right quadrant, far from every populated region of the general-case plot: the residue to inspect first. In an experimental structure, check the density for a flipped peptide plane; in a model, check the alignment or the loop that produced it.
> 5. **Summary line.** 11 residues with both angles; whatever the contours say about K7, at most 10 of 11 are acceptable (91 %), well below the about 98 % expected of a structure that resembles the reference data. One outlier among 11 matters more than one among 300.

## Common misconceptions

> [!warning] "Every outlier is an error"
> Outliers are residues to inspect, not to delete. Some are genuinely strained and well ordered: the γ-turn conformation near (+75°, −60°) was long counted as forbidden yet occurs in well-ordered parts of good structures.[^lovell]

> [!warning] "A clean Ramachandran plot means a correct structure"
> The plot tests local backbone stereochemistry. A model with a wrong fold, a shifted alignment or a misplaced domain can have perfect (φ, ψ), especially if those angles were restrained during modelling. Global accuracy needs other measures ([[Root-Mean-Square Deviation]], [[Structure Model Quality Assessment]]).

> [!warning] "The square has edges"
> −180° and +180° are the same angle. Points near the top and bottom edges (or left and right) are neighbours, and averaging or clustering angles with ordinary arithmetic gives nonsense near the edges.

> [!warning] "One plot fits all residues"
> Gly, Pro and the residue before Pro have their own allowed regions.[^lovell] A Gly at positive φ is normal; the same point for Ala is an outlier.

## Exercises

> [!question] Exercise 1 (L2)
> Assign each residue to a region of the plot (αR, β, αL, or none of these) and say which deserve a second look: (−65°, −40°), (−130°, +150°), (+80°, +10°) for Gly, (+80°, +10°) for Leu, (−60°, +140°) for Pro, (0°, +90°) for Ala.

> [!success]- Solution
> αR; β; αL, normal for Gly; αL for Leu, rare for a non-Gly residue,[^berg][^lovell] so inspect it; upper-left quadrant at φ near −60°, compatible with the narrow φ range of Pro; φ = 0° for Ala lies far from every populated region, so inspect it. The answer for borderline points always depends on the residue class's contours.

> [!question] Exercise 2 (L2)
> A strand residue has ψ = +170° in one model and ψ = −175° in another. What is the angular difference? What is the circular mean of 170°, −175° and 180°?

> [!success]- Solution
> $\Delta = ((170 - (-175) + 180) \bmod 360) - 180 = (525 \bmod 360) - 180 = 165 - 180 = -15°$: the two values are 15° apart, not 345°. The circular mean of 170°, −175° and 180° is close to 178° (the vectors point around 180°), while the arithmetic mean, 58.3°, is meaningless.

> [!question] Exercise 3 (L2)
> Explain from symmetry why the glycine plot is nearly symmetric through the origin and the alanine plot is not. Where does the mirror image of an α helix appear on the plot?

> [!success]- Solution
> A mirror reflection changes the sign of every torsion, so it maps (φ, ψ) to (−φ, −ψ). Gly is not chiral: the mirror image of an allowed Gly conformation is the same chemistry, hence also allowed. Ala has a Cβ on a chiral Cα: the mirror image would be D-alanine, so for L-Ala the image of an allowed point need not be allowed, and the right-handed helix is favored over its mirror.[^berg] The mirror of αR (−57°, −47°) is αL (+57°, +47°).

> [!question] Exercise 4 (L3, Python)
> Using `angles` and `nearest_region` from the code above, compute the fraction of residues with both angles in each region. Then explain what the 50° cutoff hides and why a published validation report gives three classes per residue class instead.

> [!success]- Solution
> ```python
> from collections import Counter
>
> inner = [(phi, psi) for phi, psi in angles if phi is not None and psi is not None]
> counts = Counter(nearest_region(phi, psi) for phi, psi in inner)
> print({name: round(n / len(inner), 2) for name, n in counts.most_common()})
> ```
> ```text
> {'alpha-R': 0.45, 'outside': 0.18, 'beta (anti)': 0.18, 'alpha-L': 0.09, 'beta (par)': 0.09}
> ```
> 18 % "outside" (K7 and K12) lumps together a residue in a populated area between helix and strand and a genuine outlier. A single cutoff around four points cannot follow the real shape of the regions, which are irregular, and ignores the residue type. Empirical contours per residue class (general, Gly, Pro, pre-Pro), with favored and allowed levels, solve both problems.[^lovell]

> [!question] Exercise 5 (L3, Python)
> Build a fully extended chain (φ = ψ = 180°) with `build_chain` and measure the Cα–Cα distance of consecutive residues and the mean advance per residue over four residues. Compare with the 3.5 Å per residue of a β strand ([[Protein Secondary Structure]]).

> [!success]- Solution
> ```python
> ext = build_chain([(180.0, 180.0)] * 6)
> print(round(math.dist(ext[0]["CA"], ext[1]["CA"]), 2), round(math.dist(ext[0]["CA"], ext[4]["CA"]) / 4, 2))
> ```
> ```text
> 3.8 3.64
> ```
> Consecutive Cα atoms of trans peptides are 3.8 Å apart in this geometry, and the fully extended chain advances 3.64 Å per residue, the maximum the backbone allows. Real strands, about 3.5 Å per residue,[^berg] are slightly less extended: their (φ, ψ) lie near, not at, (180°, 180°).

> [!question] Exercise 6 (L3, Python)
> Mirror the invented backbone through the plane $x = 0$ and recompute (φ, ψ) for residues 2, 8 and 12. Explain how a validation report would reveal a mirrored model.

> [!success]- Solution
> ```python
> mirror = [{atom: (-x, y, z) for atom, (x, y, z) in res.items()} for res in chain]
> for i in (2, 8, 12):
>     print(SEQ[i - 1] + str(i), [round(x, 1) for x in angles[i - 1]], "->", [round(x, 1) for x in phi_psi(mirror)[i - 1]])
> ```
> ```text
> A2 [-60.0, -45.0] -> [60.0, 45.0]
> G8 [75.0, 20.0] -> [-75.0, -20.0]
> K12 [60.0, -120.0] -> [-60.0, 120.0]
> ```
> Every angle changes sign, as predicted. The helix residues jump to αL and the strands to the lower-right quadrant, so most non-Gly residues of a mirrored model become outliers: a plot with the bulk of its points at positive φ is the signature of a mirrored structure, not of an unusual protein.

## Mastery checklist

- [ ] 1 Recognized: I can say what φ and ψ are and name the αR, β and αL regions of the plot.
- [ ] 2 Understood: I can explain why most of the plane is empty, why positive φ is rare except for Gly, why Pro and pre-Pro have their own plots, and why the axes wrap around.
- [ ] 3 Practiced: I can compute (φ, ψ) from backbone coordinates, use circular differences and means, and classify residues in Python.
- [ ] 4 Applied: I read the Ramachandran section of the validation report of a real PDB entry, located its outliers in a viewer ([[Molecular Visualization]]) and compared it with the predicted model of the same protein.
- [ ] 5 Explained: I can teach the difference between the steric map and empirical contours, why a clean plot does not prove a correct model, and how a mirrored model shows up.

## References

[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of primary and secondary structure: the torsion angles φ and ψ, the steric exclusion of most (φ, ψ) combinations (Ramachandran diagram), the preference for right-handed helices, the extended β strand (3.5 Å per residue) and the rigid ring of proline.
[^lehninger]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021), treatment of secondary structure: typical φ and ψ values of the α helix and of parallel and antiparallel β sheets.
[^rama63]: [[Ramachandran 1963 - Stereochemistry of Polypeptide Chain Configurations]], Ramachandran GN, Ramakrishnan C, Sasisekharan V, *Journal of Molecular Biology* 7:95-99.
[^lovell]: [[Lovell 2003 - Structure Validation by C-alpha Geometry]], Lovell SC et al., *Proteins* 50:437-450: reference data, general, Gly, Pro and pre-Pro contours, γ-turn region, Cβ deviation; 98 % favored level as labelled in MolProbity reports.
[^afdb]: [[AlphaFold Protein Structure Database]]: predicted models distributed with per-residue confidence and predicted aligned error.
[^biopython]: [[Biopython]], `Bio.PDB` structure module (tool documentation, tier C; method checked in the installed release).
