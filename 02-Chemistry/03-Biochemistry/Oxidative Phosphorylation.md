---
aliases:
  - OXPHOS
  - Electron Transport Chain
  - Respiratory Chain
  - Chemiosmosis
  - Chemiosmotic Theory
  - ATP Synthase
  - Phosphorylation oxydative
tags:
  - type/concept
  - domain/chemistry
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Metabolism]]"
  - "[[ATP]]"
  - "[[Mitochondrion]]"
  - "[[Reduction Potential]]"
  - "[[Membrane Potential]]"
  - "[[Citric Acid Cycle]]"
related:
  - "[[Glycolysis]]"
  - "[[Chemical Potential]]"
  - "[[Cofactor]]"
  - "[[Microbial Metabolism]]"
  - "[[Fatty Acid Metabolism]]"
  - "[[Mitochondrial DNA]]"
  - "[[Molecular Motor]]"
  - "[[Stoichiometric Matrix]]"
  - "[[Flux Balance Analysis]]"
  - "[[Genome-Scale Metabolic Model]]"
projects: []
sources:
  - "[[Biochemistry (Berg)]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Biology 2e (OpenStax)]]"
  - "[[Microbiology (OpenStax)]]"
  - "[[MIT 5.07SC - Biological Chemistry I]]"
  - "[[Mitchell 1961 - Coupling of Phosphorylation to Electron and Hydrogen Transfer by a Chemi-Osmotic Type of Mechanism]]"
  - "[[Watt 2010 - Bioenergetic Cost of Making an Adenosine Triphosphate Molecule in Animal Mitochondria]]"
  - "[[Anderson 1981 - Sequence and Organization of the Human Mitochondrial Genome]]"
  - "[[Orth 2010 - What Is Flux Balance Analysis]]"
  - "[[ExplorEnz]]"
---

# Oxidative Phosphorylation

> [!abstract]
> Oxidative phosphorylation makes most of a cell's ATP in two coupled steps: the electron transport chain passes electrons from NADH and FADH₂ to O₂ and uses the energy to pump protons across the inner mitochondrial membrane, and ATP synthase lets the protons flow back and uses their energy to make ATP.

## Definition

**Oxidative phosphorylation** is the process in which ATP is formed as electrons are transferred from NADH or FADH₂ to O₂ by a series of membrane-bound carriers, the **electron transport chain** (respiratory chain).[^berg][^os-resp] In eukaryotes it takes place in the inner mitochondrial membrane ([[Mitochondrion]]); in prokaryotes, in the plasma membrane ([[Microbial Metabolism]]).[^alberts14] Electron transport and ATP synthesis are coupled by a proton gradient, the **proton-motive force**: this is **chemiosmosis**.[^berg][^alberts14][^mitchell]

## Why it matters

- **It is where the electrons of catabolism pay off.** [[Glycolysis]], pyruvate dehydrogenase and the [[Citric Acid Cycle]] make only 4 ATP per glucose directly; the 10 NADH and 2 FADH₂ they produce yield the rest, about 26 more ([[Metabolism#Worked example]]).[^berg]
- **ATP yields are model parameters.** In a genome-scale metabolic model, the chain and ATP synthase are reactions whose stoichiometric coefficients (protons pumped, protons per ATP) set how much ATP, hence how much biomass, a substrate supports ([[Flux Balance Analysis]], [[Genome-Scale Metabolic Model]]).[^orth] The Computational representation builds such a model in miniature.
- **Two genomes encode it.** The 13 proteins encoded by human mitochondrial DNA include cytochrome c oxidase subunits, cytochrome b and an ATP synthase subunit;[^anderson] the other subunits are nuclear. Variant interpretation for mitochondrial disease therefore spans [[Mitochondrial DNA]] and nuclear genes.[^berg]
- **Annotations move.** In 2018 the IUBMB created EC class 7, translocases; enzymes that move protons across membranes now sit in EC 7.1, and several, such as proton-transporting ATPases, had been classified as hydrolases (EC 3.6.3.-).[^explorenz] Older genome annotations can carry the retired numbers.

## Core (L2)

### Three steps: oxidize, pump, phosphorylate

![[respiratory-chain-atp-synthase-membrane.svg]]

Electrons from NADH (via Complex I) or from FADH₂ (via Complex II, succinate dehydrogenase, also a citric acid cycle enzyme) reach ubiquinone (Q), then flow through Complex III, cytochrome c and Complex IV to O₂, which is reduced to water. Complexes I, III and IV use the free energy of these transfers to pump protons from the matrix (N side) to the intermembrane space (P side); the protons return through ATP synthase, which turns their flow into ATP synthesis.[^berg][^alberts14]

### The electron transport chain

Electrons go from carriers of low reduction potential to carriers of high potential, so each transfer releases free energy ($\Delta G = -nF\Delta E$, [[Reduction Potential]]). From NADH to O₂ the total is about −220 kJ/mol.[^berg]

| Complex | Electrons from → to | Prosthetic groups ([[Cofactor]]) | H⁺ pumped per 2 e⁻ |
|---|---|---|---:|
| I, NADH-Q oxidoreductase | NADH → Q | FMN, Fe-S clusters | 4 |
| II, succinate-Q reductase | succinate (via FADH₂) → Q | FAD, Fe-S clusters | 0 |
| III, Q-cytochrome c oxidoreductase | QH₂ → cytochrome c | hemes b and c₁, Fe-S (Rieske) | 4 |
| IV, cytochrome c oxidase | cytochrome c → O₂ | hemes a and a₃, copper centers | 2 |

Data from Berg.[^berg] Two mobile carriers link the complexes: **ubiquinone**, a lipid-soluble quinone that diffuses in the membrane and carries two electrons, and **cytochrome c**, a small water-soluble protein on the P side that carries one. Complex III converts the two-electron currency of QH₂ into the one-electron currency of cytochrome c through the **Q cycle**, which is also how it releases four protons on the P side per QH₂ pair.[^berg] Complex IV reduces O₂ with four electrons: per O₂ it takes four "chemical" protons from the matrix to form two H₂O and pumps four more.[^berg]

Totals per electron pair: **10 H⁺ for NADH** (I + III + IV) and **6 H⁺ for FADH₂** (III + IV), since electrons entering at Q skip Complex I.[^berg]

### Chemiosmosis

In 1961 Peter Mitchell proposed that electron transport and phosphorylation are not coupled by a high-energy chemical intermediate, as was then assumed by analogy with substrate-level phosphorylation, but through the membrane itself.[^mitchell] In the form textbooks now give, the pumps build a proton gradient across the inner membrane, which is impermeable to protons, and the gradient drives ATP synthesis.[^alberts14] The **proton-motive force** has two parts, an electrical potential (matrix negative) and a pH difference (matrix more alkaline); [[Mitochondrion#Mathematical representation]] combines them into one number, $\Delta p$, about 61.5 mV per pH unit at 37 °C.[^alberts14]

Two lines of evidence made the theory standard. First, synthetic vesicles containing a light-driven bacterial proton pump (bacteriorhodopsin) and ATP synthase made ATP in the light, with no respiratory chain at all: a proton gradient is enough.[^berg] Second, **uncouplers** such as 2,4-dinitrophenol, which carry protons across the membrane, let oxidation continue while ATP synthesis stops: the gradient is the link.[^berg]

### ATP synthase

ATP synthase has two parts: **F₀**, in the membrane, with a ring of c subunits, and **F₁**, in the matrix, with three αβ pairs around a central γ subunit.[^berg] Protons crossing F₀ turn the c ring and the attached γ stalk; the asymmetric γ forces each β subunit through three states in turn, **loose** (binds ADP + Pᵢ), **tight** (holds ATP) and **open** (releases ATP): the **binding-change mechanism**. Rotation has been seen directly in single-molecule experiments.[^berg][^alberts14]

The surprising part: in the tight site, ATP forms from ADP and Pᵢ with little free-energy change. Proton flow is needed to **release** the tightly bound ATP, not to make the bond.[^berg] The machine is reversible: ATP hydrolysis can drive it backward as a proton pump ([[Molecular Motor]]).[^alberts14]

ATP made in the matrix must reach the cytosol. The **ATP-ADP translocase** exchanges ATP⁴⁻ out for ADP³⁻ in, a movement of one negative charge driven by the membrane potential, and the phosphate carrier imports Pᵢ with a proton: transport also spends the proton-motive force.[^berg]

### Coupling and control

Electrons flow to O₂ only if ATP can be made: when ADP is scarce, the proton gradient builds up until pumping stalls, and O₂ consumption falls. This **respiratory control** ties the rate of oxidation to the demand for ATP.[^berg] Inhibitors and uncouplers dissect the system:[^berg]

| Agent | Target | Effect on O₂ use | Effect on ATP synthesis |
|---|---|---|---|
| Rotenone, amytal | Complex I | stops (NADH-linked substrates) | stops |
| Antimycin A | Complex III | stops | stops |
| Cyanide, azide, CO | Complex IV | stops | stops |
| Oligomycin | ATP synthase (F₀) | falls (respiratory control) | stops |
| 2,4-Dinitrophenol | none (proton carrier) | rises | stops |

Brown adipose tissue uncouples on purpose: **thermogenin** (uncoupling protein 1) lets protons back into the matrix without ATP synthesis, so the energy of oxidation is released as heat.[^berg]

### ATP yield of glucose

With measured ratios of about **2.5 ATP per NADH** and **1.5 per FADH₂** (P/O ratios, ATP per pair of electrons, that is per O atom reduced),[^berg] the tally per glucose is:

| Source | Per glucose | ATP |
|---|---|---:|
| Glycolysis, substrate level (net) | 2 ATP | 2 |
| Citric acid cycle, substrate level | 2 GTP | 2 |
| Glycolysis NADH (cytosol) | 2 | 3 or 5 |
| Pyruvate dehydrogenase NADH | 2 | 5 |
| Citric acid cycle NADH | 6 | 15 |
| Citric acid cycle FADH₂ | 2 | 3 |
| **Total** | | **30 or 32** |

The ambiguity is cytosolic NADH, which cannot cross the inner membrane. The **glycerol 3-phosphate shuttle** hands its electrons to FAD and then to Q (1.5 ATP each); the **malate-aspartate shuttle** delivers them to matrix NAD⁺ (2.5 ATP each).[^berg] About 30 ATP per glucose is the usual estimate.[^berg]

## Advanced (L3)

- **Non-integer stoichiometry.** P/O ratios need not be whole numbers, because they are ratios of two independent machines: protons pumped per electron pair and protons consumed per ATP.[^berg] The older figures of 3 and 2, giving a theoretical maximum of 38 ATP per glucose, assumed integral coupling;[^m8] no single mechanism produces both (Exercise 3).
- **The c ring sets the cost.** One full turn of F₀ moves one proton per c subunit and makes 3 ATP in F₁. The bovine ring has 8 c subunits, so animal mitochondria pay 8/3 ≈ 2.7 H⁺ per ATP made by the enzyme, and vertebrates very probably share this ring; yeast has 10 (about 3.3 H⁺ per ATP), and rings of 10 to 15 occur in fungi, bacteria and chloroplasts.[^watt] Adding one proton for transport gives 11/3 H⁺ per cytosolic ATP and P/O ratios of about 2.7 and 1.6 (Computational representation).
- **Thermodynamic bounds.** The free energy of NADH oxidation caps how many protons can be pumped ([[Reduction Potential#Advanced (L3)]]); the free energy of ATP synthesis in the cell sets the minimum number of protons per ATP at a given $\Delta p$ (Exercise 4). Both stoichiometries must fit between those bounds.
- **Leaks and radicals.** Partial reduction of O₂ produces superoxide and hydrogen peroxide; the chain is a major source of these reactive oxygen species, which cells detoxify with enzymes and with glutathione kept reduced by NADPH ([[Pentose Phosphate Pathway]]).[^berg]
- **Mitochondrial disease.** Defects of the chain or ATP synthase cause mitochondrial diseases; Berg's example is Leber hereditary optic neuropathy, caused by single base substitutions in mitochondrial DNA, one of which changes a subunit of Complex I.[^berg] Because mtDNA is present in many copies, such variants can be heteroplasmic ([[Mitochondrion#Advanced (L3)]]).

## Frontier (M1)

- **Yields are species parameters.** A c10 or c15 organism has a lower P/O than a vertebrate with the same chain,[^watt] and the number of protons pumped per electron pair also varies between species.[^m8] A model for a new organism that copies these coefficients from another species without curation inherits that species' P/O, and its predicted growth yields on every carbon source scale with it ([[Genome-Scale Metabolic Model]]).
- **Model checks.** A reconstruction in which protons can cross the membrane through a loop of transport reactions can make ATP without oxidizing anything. Under $Sv = 0$, a correct model with every substrate uptake closed cannot make ATP, so this is a cheap test of a reconstruction ([[Flux Balance Analysis]]).
- **Reading the genome.** Which complexes and which ATP synthase a genome encodes is a first estimate of its chain's proton stoichiometry, hence of its P/O ([[Microbial Metabolism]], [[Gene Annotation]]).

## Mathematical representation

**Free energy of the gradient.** With $\Delta p$ the proton-motive force in volts and $F = 96.485$ kJ mol⁻¹ V⁻¹, moving one mole of protons back into the matrix releases $F\Delta p$ ([[Mitochondrion#Mathematical representation]], [[Chemical Potential]]).

**Proton bookkeeping.** Let $h_X$ be the protons pumped per electron pair from carrier $X$ ($h_{\mathrm{NADH}} = 10$, $h_{\mathrm{FADH_2}} = 6$), $n_c$ the number of c subunits and $t$ the protons spent on transport per ATP. Then

$$\frac{\mathrm{H^+}}{\mathrm{ATP}} = \frac{n_c}{3} + t, \qquad \mathrm{P/O}_X = \frac{h_X}{n_c/3 + t}.$$

> [!tip] In plain words
> One turn of the enzyme uses one proton per c subunit and makes 3 ATP: divide by 3, then add the transport cost. With an invented 12 subunits and 1 proton for transport, one ATP costs 5 protons, so 10 protons pay for 2.

**Yield.** With $s$ ATP made by substrate-level phosphorylation and $N_X$ electron pairs from carrier $X$,

$$Y = s + \sum_X N_X \cdot \mathrm{P/O}_X.$$

> [!tip] In plain words
> Total ATP is the ATP made directly plus what each carrier earns: its number of electron pairs times the ATP per pair, added up (Σ). With invented numbers, 2 made directly and 4 pairs worth 2.5 each give 12.

For glucose, $s = 4$, $N_{\mathrm{NADH}} = 8$ (matrix) plus 2 (cytosol, counted as NADH or FADH₂ according to the shuttle) and $N_{\mathrm{FADH_2}} = 2$.

**Thermodynamic condition.** ATP synthesis can proceed only if the protons spent release at least the free energy it costs:

$$\left(\frac{n_c}{3} + t\right) F\,\Delta p \;\ge\; \Delta G_{\mathrm{ATP\,synthesis}}.$$

> [!tip] In plain words
> On the left, what the protons pay: their number times the energy released by a mole of them. On the right, the price of the ATP. If a mole of protons pays 20 kJ and the ATP costs 50 (invented), it takes at least three.

**Steady state.** In a [[Stoichiometric Matrix]] with separate species $\mathrm{H^+_N}$ and $\mathrm{H^+_P}$ on each side, the steady-state condition $Sv = 0$ for protons forces the ATP synthase flux to equal (protons pumped)/(H⁺ per ATP): the P/O ratio is a consequence of the proton balance.[^orth]

## Computational representation

ATP bookkeeping, with P/O ratios either assumed (textbook) or derived from the proton stoichiometry:

```python
from fractions import Fraction as Fr

SUBSTRATE_LEVEL_ATP = 4                        # 2 net in glycolysis + 2 GTP in the citric acid cycle
CARRIERS_PER_GLUCOSE = {"NADH_cytosol": 2, "NADH": 8, "FADH2": 2}   # 8 = 2 (PDH) + 6 (cycle)
SHUTTLE_DELIVERS = {"glycerol 3-phosphate": "FADH2", "malate-aspartate": "NADH"}
PUMPED_PER_PAIR = {"I": 4, "III": 4, "IV": 2}   # H+ moved to the P side per 2 e-
ENTRY_PATH = {"NADH": ("I", "III", "IV"), "FADH2": ("III", "IV")}

def atp_per_glucose(p_o: dict, shuttle: str = "glycerol 3-phosphate") -> float:
    """Total ATP per glucose; p_o = ATP per electron pair for each carrier."""
    total = SUBSTRATE_LEVEL_ATP
    for carrier, n in CARRIERS_PER_GLUCOSE.items():
        total += n * p_o[SHUTTLE_DELIVERS[shuttle] if carrier == "NADH_cytosol" else carrier]
    return total

def protons_per_atp(c_subunits: int, transport: int = 1) -> Fr:
    """c ring of n subunits: n H+ per turn, 3 ATP per turn, plus H+ for Pi/ATP transport."""
    return Fr(c_subunits, 3) + transport

def p_o_ratio(carrier: str, c_subunits: int) -> float:
    pumped = sum(PUMPED_PER_PAIR[c] for c in ENTRY_PATH[carrier])
    return float(pumped / protons_per_atp(c_subunits))

for shuttle in SHUTTLE_DELIVERS:
    print(f"P/O 2.5 and 1.5, {shuttle}: {atp_per_glucose({'NADH': 2.5, 'FADH2': 1.5}, shuttle):.1f} ATP")
for c in (8, 10):
    p_o = {k: p_o_ratio(k, c) for k in ENTRY_PATH}
    print(f"c{c}: {float(protons_per_atp(c)):.2f} H+/ATP, P/O NADH {p_o['NADH']:.2f}, "
          f"FADH2 {p_o['FADH2']:.2f}, glucose {atp_per_glucose(p_o):.1f} ATP")
```

```text
P/O 2.5 and 1.5, glycerol 3-phosphate: 30.0 ATP
P/O 2.5 and 1.5, malate-aspartate: 32.0 ATP
c8: 3.67 H+/ATP, P/O NADH 2.73, FADH2 1.64, glucose 32.4 ATP
c10: 4.33 H+/ATP, P/O NADH 2.31, FADH2 1.38, glucose 28.0 ATP
```

The chain as a toy stoichiometric matrix (invented and simplified: chemical protons and charges omitted, protons counted only as pumped), one dictionary per column of $S$. The proton balance alone fixes ATP per NADH:

```python
H_PER_ATP = protons_per_atp(8)                 # 11/3 for a c8 ring
REACTIONS = {
    "NADH_in":   {"NADH": 1},
    "complex_I": {"NADH": -1, "Q": -1, "NAD+": 1, "QH2": 1, "H_N": -4, "H_P": 4},
    "III_IV":    {"QH2": -1, "O2": Fr(-1, 2), "Q": 1, "H2O": 1, "H_N": -6, "H_P": 6},
    "ATP_synth": {"ADP": -1, "Pi": -1, "ATP": 1, "H_P": -H_PER_ATP, "H_N": H_PER_ATP},
    "ATP_use":   {"ATP": -1, "ADP": 1, "Pi": 1},
    "exchange":  {"NAD+": -1, "O2": Fr(1, 2), "H2O": -1},     # NAD+ out, O2 in, water out
}

def unbalanced(reactions: dict, v: dict) -> dict:
    """Nonzero entries of S v: the species not at steady state for fluxes v."""
    out = {}
    for r, flux in v.items():
        for species, coeff in reactions[r].items():
            out[species] = out.get(species, 0) + coeff * flux
    return {s: str(x) for s, x in out.items() if x != 0}

atp = Fr(10) / H_PER_ATP                       # 30/11 ATP per NADH
v = {"NADH_in": 1, "complex_I": 1, "III_IV": 1, "ATP_synth": atp, "ATP_use": atp, "exchange": 1}
print("ATP per NADH:", atp, "=", round(float(atp), 3), "| unbalanced:", unbalanced(REACTIONS, v))
print("with 3 ATP per NADH:", unbalanced(REACTIONS, dict(v, ATP_synth=3, ATP_use=3)))
```

```text
ATP per NADH: 30/11 = 2.727 | unbalanced: {}
with 3 ATP per NADH: {'H_N': '1', 'H_P': '-1'}
```

Claiming 3 ATP per NADH would require one proton per NADH from nowhere: the model rejects it. Real models use the same logic at scale, with $S$ as a [[Sparse Matrix]] and linear programming to choose $v$ ([[Flux Balance Analysis]]).

## Worked example

> [!example] From one glucose to about 30 ATP, and a sanity check
> 1. **Electrons collected** ([[Metabolism#Worked example]]): 10 NADH (2 cytosolic, 8 in the matrix) and 2 FADH₂, plus 4 ATP or GTP by substrate-level phosphorylation.
> 2. **Protons pumped**: matrix NADH $8 \times 10 = 80$; FADH₂ $2 \times 6 = 12$; cytosolic NADH via the glycerol 3-phosphate shuttle enters at Q, $2 \times 6 = 12$. Total 104 H⁺.
> 3. **ATP made** at 4 H⁺ per ATP (the round figure behind P/O = 2.5 and 1.5): $104 / 4 = 26$, plus 4 by substrate level: **30 ATP**. With the malate-aspartate shuttle, $2 \times 10$ replaces $2 \times 6$: $112/4 + 4 = 32$.
> 4. **Energy check.** At an illustrative $\Delta p = 0.20$ V, each mole of protons releases $96.485 \times 0.20 = 19.3$ kJ; 4 protons release 77 kJ, more than the roughly 57 kJ/mol needed to make ATP in a cell ([[ATP]]). The coupling is thermodynamically possible with a margin, which is what drives it forward.
> 5. **Efficiency.** Complete oxidation of glucose releases about 2870 kJ/mol under standard conditions;[^berg] 30 ATP store about $30 \times 57 \approx 1700$ kJ/mol under cellular conditions, roughly 60 %, an order of magnitude only (one cellular value for every ATP).

## Common misconceptions

> [!warning] "The electron transport chain makes ATP"
> The chain makes a proton gradient; only ATP synthase makes ATP. The two can be separated: uncouplers keep the chain running with no ATP, and a light-driven pump can drive ATP synthase with no chain.[^berg]

> [!warning] "Glucose gives 36 or 38 ATP"
> Those totals assume integral P/O ratios of 3 and 2. Measured ratios near 2.5 and 1.5 give about 30 to 32, and the true value depends on the c ring, transport costs, the shuttle and proton leaks.[^berg][^watt]

> [!warning] "ATP synthase spends energy to form the phosphoanhydride bond"
> In the tight site, ATP forms spontaneously; the energy of proton flow is spent to release ATP from the enzyme through a conformational change.[^berg]

> [!warning] "The O₂ we breathe ends up in CO₂"
> O₂ is the final electron acceptor and is reduced to water by Complex IV. The CO₂ comes from decarboxylations at pyruvate dehydrogenase and in the citric acid cycle.[^berg]

## Exercises

> [!question] Exercise 1 (L2)
> Order the carriers from NADH to O₂. Where do electrons from succinate enter, which complexes do they skip, and why does that lower the ATP yield?

> [!success]- Solution
> NADH → Complex I → Q → Complex III → cytochrome c → Complex IV → O₂. Succinate is oxidized by Complex II, which reduces Q directly, so its electrons skip Complex I, one of the three pumps. They move 6 protons instead of 10, hence 1.5 ATP instead of 2.5. Complex II pumps none: the potential drop from succinate to Q is too small to be worth a pump.

> [!question] Exercise 2 (L2)
> Mitochondria oxidizing malate (an NADH-linked substrate) with ADP present are treated in turn with: (a) oligomycin; (b) oligomycin, then 2,4-dinitrophenol; (c) rotenone, then succinate; (d) cyanide, then 2,4-dinitrophenol. Predict O₂ consumption and ATP synthesis after each addition.

> [!success]- Solution
> (a) ATP synthesis stops; the gradient is no longer used, so it builds up and O₂ use falls (respiratory control). (b) DNP dissipates the gradient: O₂ use resumes at a high rate, ATP synthesis stays at zero. (c) Rotenone blocks Complex I: both stop; succinate enters at Q, bypassing the block, so O₂ use and ATP synthesis resume at the lower FADH₂ ratio. (d) Cyanide blocks the last step: nothing reaches O₂, and DNP cannot help because no gradient is being made.

> [!question] Exercise 3 (L3, Python)
> Solve by hand for the c-ring size that would give a P/O of exactly 3 for NADH (with one transport proton). Then, with `p_o_ratio` and `atp_per_glucose`, compute P/O ratios and the yield per glucose for that ring and for a c15 ring. Does the ring that gives 3 for NADH also give 2 for FADH₂?

> [!success]- Solution
> $10/(n_c/3 + 1) = 3$ gives $n_c = 7$.
> ```python
> for c in (7, 15):
>     p_o = {k: p_o_ratio(k, c) for k in ENTRY_PATH}
>     print(f"c{c}: P/O NADH {p_o['NADH']:.2f}, FADH2 {p_o['FADH2']:.2f}, glucose {atp_per_glucose(p_o):.1f} ATP")
> ```
> ```text
> c7: P/O NADH 3.00, FADH2 1.80, glucose 35.2 ATP
> c15: P/O NADH 1.67, FADH2 1.00, glucose 21.3 ATP
> ```
> No: with $n_c = 7$, FADH₂ gives 1.8. The textbook pair cannot come from one machine with these pumping numbers: P/O = 3 for NADH needs 10/3 ≈ 3.33 H⁺ per ATP, while P/O = 2 for FADH₂ needs 6/2 = 3, two different costs for the same enzyme. The yield falls as the ring grows, since each ATP costs more protons.

> [!question] Exercise 4 (L3, Python)
> Synthesizing ATP in the cytosol costs about 57 kJ/mol ([[ATP]]). For $\Delta p$ = 0.15, 0.18 and 0.20 V, compute the minimum number of protons per ATP. At which $\Delta p$ would a c8 enzyme with one transport proton (11/3 H⁺ per ATP) stall? And a c10 one?

> [!success]- Solution
> ```python
> F, dG_atp = 96.485, 57.0          # kJ/(mol V), kJ/mol
> for dp in (0.15, 0.18, 0.20):
>     print(f"dp = {dp:.2f} V: {F*dp:.1f} kJ/mol H+, minimum {dG_atp/(F*dp):.2f} H+ per ATP")
> for c in (8, 10):
>     print(f"c{c} stalls below {dG_atp / (F * float(protons_per_atp(c))):.3f} V")
> ```
> ```text
> dp = 0.15 V: 14.5 kJ/mol H+, minimum 3.94 H+ per ATP
> dp = 0.18 V: 17.4 kJ/mol H+, minimum 3.28 H+ per ATP
> dp = 0.20 V: 19.3 kJ/mol H+, minimum 2.95 H+ per ATP
> c8 stalls below 0.161 V
> c10 stalls below 0.136 V
> ```
> With 11/3 ≈ 3.67 protons, synthesis stalls below about 0.16 V; with 13/3 ≈ 4.33 (c10), below about 0.14 V. A smaller ring makes more ATP per oxygen but needs a stronger gradient: yield and driving force trade off.

> [!question] Exercise 5 (M1, Python)
> In the toy model, replace `NADH_in` and `complex_I` by a succinate supply and a Complex II reaction (`succinate + Q → fumarate + QH2`, no protons), and export fumarate instead of NAD⁺. Find the steady-state ATP flux per succinate, check $Sv = 0$, and compare ATP per O atom with the NADH model. What would a heteroplasmic Complex I defect do to a patient's cells?

> [!success]- Solution
> ```python
> R2 = {k: r for k, r in REACTIONS.items() if k not in ("NADH_in", "complex_I", "exchange")}
> R2["succinate_in"] = {"succinate": 1}
> R2["complex_II"] = {"succinate": -1, "Q": -1, "fumarate": 1, "QH2": 1}
> R2["exchange"] = {"fumarate": -1, "O2": Fr(1, 2), "H2O": -1}
> atp2 = Fr(6) / H_PER_ATP
> v2 = {"succinate_in": 1, "complex_II": 1, "III_IV": 1, "ATP_synth": atp2, "ATP_use": atp2, "exchange": 1}
> print("ATP per succinate:", atp2, "=", round(float(atp2), 3), "| unbalanced:", unbalanced(R2, v2))
> ```
> ```text
> ATP per succinate: 18/11 = 1.636 | unbalanced: {}
> ```
> Both models reduce one O atom per electron pair, so ATP per O falls from 2.73 to 1.64. In cells with a high fraction of defective Complex I, NADH-linked oxidation, the main route, is impaired; succinate oxidation still works at the lower ratio, and NADH accumulates, which also slows the dehydrogenases that need NAD⁺. The severity depends on the heteroplasmy fraction in each tissue ([[Mitochondrion#Advanced (L3)]]).

## Mastery checklist

- [ ] 1 Recognized: I can name the four complexes, the two mobile carriers and ATP synthase, and say where each sits.
- [ ] 2 Understood: I can explain chemiosmosis, the two parts of the proton-motive force, the binding-change mechanism and respiratory control.
- [ ] 3 Practiced: I can predict the effects of inhibitors and uncouplers and compute ATP yields with either shuttle, by hand and in Python.
- [ ] 4 Applied: I checked the ATP synthase and chain stoichiometries of a real genome-scale model and how its predicted yield changes when I change them.
- [ ] 5 Explained: I can teach why P/O ratios are not integers, how the c ring sets the proton cost per ATP, and the thermodynamic limits on both stoichiometries.

## References

[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of oxidative phosphorylation (the four complexes with their prosthetic groups, ubiquinone, cytochrome c and the Q cycle; proton pumping and its stoichiometry; reconstituted vesicles with bacteriorhodopsin and ATP synthase; F₀ and F₁, the binding-change mechanism, direct observation of rotation, proton flow releasing ATP; ATP-ADP translocase and phosphate carrier; glycerol 3-phosphate and malate-aspartate shuttles; P/O of about 2.5 and 1.5 and the yield of about 30 ATP per glucose; standard free energy of glucose oxidation; respiratory control, inhibitors, uncouplers and thermogenin; reactive oxygen species; mitochondrial diseases including Leber hereditary optic neuropathy) and of the citric acid cycle (succinate dehydrogenase).
[^alberts14]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), ch. 14 "Energy Conversion: Mitochondria and Chloroplasts" (chemiosmotic coupling in mitochondria and bacteria, the proton-motive force as membrane potential plus pH gradient, the rotary ATP synthase and its reversibility).
[^os-resp]: [[Biology 2e (OpenStax)]], chapter "Cellular Respiration" (electron transport chain, chemiosmosis and ATP synthase).
[^mitchell]: [[Mitchell 1961 - Coupling of Phosphorylation to Electron and Hydrogen Transfer by a Chemi-Osmotic Type of Mechanism]], *Nature* 191:144-148.
[^watt]: [[Watt 2010 - Bioenergetic Cost of Making an Adenosine Triphosphate Molecule in Animal Mitochondria]], *PNAS* 107:16823-16827 (bovine c8 ring, 2.7 H⁺ per ATP, c rings of other species).
[^anderson]: [[Anderson 1981 - Sequence and Organization of the Human Mitochondrial Genome]], *Nature* 290:457-465 (13 protein-coding genes, including cytochrome c oxidase subunits I to III, ATPase subunit 6 and cytochrome b).
[^m8]: [[Microbiology (OpenStax)]], ch. 8 "Microbial Metabolism" (electron transport in the prokaryotic plasma membrane; the theoretical maximum ATP yield; proton pumping per electron pair varying between species).
[^orth]: [[Orth 2010 - What Is Flux Balance Analysis]], *Nature Biotechnology* (stoichiometric matrix, steady state $Sv = 0$, optimization under bounds).
[^explorenz]: [[ExplorEnz]], the IUBMB Enzyme List: class EC 7 (translocases) added in 2018, subclass 7.1 for translocation of hydrons, and enzymes formerly classified as ATPases (EC 3.6.3.-).
