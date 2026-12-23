---
aliases:
  - SSP
  - Protein Secondary Structure Prediction
  - Three-State Prediction
  - Chou-Fasman Method
  - PSIPRED
  - Prédiction de structure secondaire
tags:
  - type/concept
  - domain/bioinformatics
  - domain/computer-science
  - domain/statistics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Protein Secondary Structure]]"
  - "[[Secondary Structure Assignment]]"
  - "[[Amino Acid]]"
  - "[[Multiple Sequence Alignment]]"
  - "[[Cross-Validation]]"
related:
  - "[[Ramachandran Plot]]"
  - "[[Hydropathy Plot]]"
  - "[[PSI-BLAST]]"
  - "[[Position Weight Matrix]]"
  - "[[Neural Network]]"
  - "[[Confusion Matrix]]"
  - "[[Protein Structure Prediction]]"
  - "[[Protein Language Model]]"
  - "[[AlphaFold]]"
  - "[[Intrinsically Disordered Region]]"
projects: []
sources:
  - "[[Biochemistry (Berg)]]"
  - "[[Chou 1974 - Prediction of Protein Conformation]]"
  - "[[Rost 1993 - Prediction of Protein Secondary Structure at Better than 70% Accuracy]]"
  - "[[Jones 1999 - Protein Secondary Structure Prediction Based on Position-Specific Scoring Matrices]]"
  - "[[Altschul 1997 - Gapped BLAST and PSI-BLAST - A New Generation of Protein Database Search Programs]]"
  - "[[Kabsch 1983 - Dictionary of Protein Secondary Structure]]"
  - "[[Jumper 2021 - Highly Accurate Protein Structure Prediction with AlphaFold]]"
  - "[[AlphaFold Protein Structure Database]]"
---

# Secondary Structure Prediction

> [!abstract]
> Secondary structure prediction guesses, for every residue of a protein sequence, whether it lies in a helix, a strand or neither, first from the preferences of single amino acids and then, far better, from the substitution patterns of its homologs read by neural networks.

## Definition

**Secondary structure prediction** is the classification of each residue of a protein sequence into secondary structure states, usually three: **H** (helix), **E** (strand) and **C** (coil, everything else), without a 3D structure. The training and test labels are the states that [[Secondary Structure Assignment]] (DSSP) computes from solved structures, reduced from eight to three.[^dssp][^jones] Methods evolved from residue conformational preferences counted in known structures[^chou] to neural networks reading profiles of aligned homologs.[^rost][^jones]

## Why it matters

- **Annotating proteins without a structure.** A predicted string shows where helices and strands are likely, which domains look all-α or all-β, and where a [[Missense Mutation]] or an insertion would fall.
- **Features for other predictors.** Predicted states can serve as an input or a consistency check when recognizing folds or building models ([[Protein Threading]], [[Protein Structure Prediction]]).
- **A model problem of machine learning in biology.** Labels from a deterministic program, windows over a sequence, evolutionary profiles as features, accuracy that depends on the label definition and on how test proteins are separated from training proteins: all of [[Statistical Learning]] in a small, well-studied case.
- **A check on predicted 3D models.** Computing DSSP on a model and comparing with a sequence-based prediction is a quick sanity test of the model ([[Structure Model Quality Assessment]]).

## Core (L2)

### The task and its score

Input: a sequence of length $L$. Output: a string of $L$ states. The usual score, **Q3**, is the fraction of residues whose predicted state equals the observed one; per-state recall (fraction of observed H, E or C residues recovered) shows which state fails ([[Confusion Matrix]]). Two reference points come before any method:

- **The baseline.** Predicting C everywhere scores the fraction of coil residues in the test set. Q3 must be read against it.
- **The label definition.** The 8 → 3 reduction is a convention; PSIPRED's reported Q3 ranges from 76.5 % to 78.3 % depending on the definition of observed secondary structure.[^jones]

### First generation: residue preferences

Each [[Amino Acid]] occurs more often in some states than in others: Ala, Glu, Leu and Met are enriched in helices; β-branched and aromatic residues (Val, Ile, Tyr, Phe, Trp) in strands; Gly, Pro, Asn, Asp and Ser in turns; Pro breaks helices.[^berg] The **propensity** of residue $a$ for state $S$ is the ratio of its frequency in $S$ to its overall frequency ([[Protein Secondary Structure#Mathematical representation]]).

Chou and Fasman (1974) turned such parameters, counted in proteins of known structure, into rules: local clusters of helix or strand formers define **nucleation sites**, which are extended toward both termini as long as the averaged parameters stay favourable.[^chou] The simplest descendant averages propensities over a window centred on each residue and picks the best state (Computational representation).

**The limit of local preferences.** The same six residues, VDLLKN, form a helix in one protein and a strand in another:[^berg] the state is decided by tertiary contacts that a window of one sequence cannot see.

### Second generation: evolutionary profiles and neural networks

Homologous proteins share their structure while their sequences diverge. Aligning homologs ([[Multiple Sequence Alignment]]) therefore shows, at each position, the set of residues compatible with its structural environment: a buried strand position accepts Val, Ile, Leu, Phe; a turn position keeps Gly or Pro; a helix face alternates hydrophobic and polar residues with the 3.6-residue period. A **profile**, one residue distribution per position, carries this information; a single sequence is one random draw from it.

- **PHD** (Rost and Sander, 1993) fed alignment profiles to neural networks and was the first to pass 70 % three-state accuracy.[^rost]
- **PSIPRED** (Jones, 1999) builds the profile automatically: a [[PSI-BLAST]] search[^altschul] produces a position-specific scoring matrix (PSSM) for the query, which a two-stage neural network reads to predict H, E or C, reaching an average Q3 of 76.5 % to 78.3 %.[^jones]

```mermaid
flowchart LR
    Q["query sequence"] --> S["PSI-BLAST search<br/>against a sequence database"]
    S --> P["PSSM<br/>L positions × 20 scores"]
    P --> W1["window of positions"]
    W1 --> N1["network 1<br/>H / E / C per residue"]
    N1 --> W2["window of<br/>first-stage outputs"]
    W2 --> N2["network 2<br/>smoothed H / E / C"]
    N2 --> O["predicted string"]
```

The second stage reads the first stage's predictions for neighbouring residues, so it can learn that helices and strands come as segments of plausible length.[^jones]

## Advanced (L3)

**Evaluation is where most errors hide.**

- **Homology leakage.** A test protein homologous to a training protein lets a predictor score well by memory. Training and test sets must be split by sequence cluster or family, not at random ([[Cross-Validation]]).
- **Residues versus segments.** Q3 counts residues. A helix predicted as three fragments separated by coil can keep a decent Q3 while being useless for modelling; segment-level scores and visual inspection catch it (single-sequence output in the Computational representation).
- **Label noise.** DSSP states depend on the coordinates and on the program version,[^dssp] so two structures of one protein can disagree near segment ends; part of the remaining error is in the labels, not in the predictor.

**Why profiles help, in information terms.** A predictor that sees one sequence must infer the environment of a position from one residue; a profile gives an estimate of the whole distribution of acceptable residues. The gain is largest for positions whose residue in the query is ambiguous (Thr in a helix, Lys in a strand) but whose column in the alignment is not (column 10 in the code below). For orphan proteins with no homologs, the profile collapses to the single sequence and the advantage disappears.

## Frontier (M1)

**Without alignments?** The profile is the bottleneck for orphan proteins and the slowest step of the pipeline. Whether sequence embeddings learned without alignments can replace it is the question taken up in [[Protein Language Model]].

**Secondary structure from predicted 3D models.** AlphaFold predicts full structures from alignments and templates,[^alphafold] and the [[AlphaFold Protein Structure Database]] distributes models for more than 214 million sequences with per-residue confidence.[^afdb] Running DSSP on such a model gives an assignment-based "prediction" for most known proteins. It inherits the model's errors: in low-confidence regions, often disordered ([[Intrinsically Disordered Region]]), the computed states mean little.

**A ceiling set by the question.** Since the target is a DSSP label, which varies between structures of the same protein and between assignment conventions, no predictor can reach 100 % Q3; small differences between modern methods should be read in the light of that label noise and of the test set used.

## Mathematical representation

- **States and labels.** $\mathcal{S} = \{\mathrm{H}, \mathrm{E}, \mathrm{C}\}$; the label of residue $i$ is $y_i = \rho(d_i)$, with $d_i$ the DSSP state and $\rho$ a reduction map (for example H, G, I ↦ H; E, B ↦ E; others ↦ C).
- **Propensity window score.** With propensities $P_S(a)$ and a window of half-width $h$, the score of state $S$ at position $i$ is
$$\sigma_S(i) = \frac{1}{|W_i|} \sum_{k \in W_i} \log P_S(a_k), \qquad W_i = \{k : |k - i| \le h,\ 1 \le k \le L\},$$
and the prediction is $\hat y_i = \arg\max_S \sigma_S(i)$. Summing log-propensities treats the residues of the window as independent evidence.
  > [!tip] In plain words
  > Slide a window over the sequence and, for each state, average the log-propensities of the residues inside. The average is positive when these residues favor the state on the whole, negative when they avoid it. The state with the highest average wins.
- **Profile version.** With $p_k(a)$ the frequency of residue $a$ in alignment column $k$, replace $\log P_S(a_k)$ by its expectation $\sum_a p_k(a) \log P_S(a)$. A single sequence is the special case $p_k(a) = 1$ for $a = a_k$.
- **Window network.** A neural network maps the window $x_i \in \mathbb{R}^{(2h+1) \times m}$ ($m$ features per position, such as 20 PSSM scores plus a flag for positions beyond the chain ends) to probabilities $\pi_i = \mathrm{softmax}(W_2\, g(W_1 x_i + b_1) + b_2) \in \Delta^2$, trained by minimizing the cross-entropy $-\sum_i \log \pi_i(y_i)$ ([[Neural Network]]).
- **Scores.** $Q_3 = \frac{1}{L}\sum_i \mathbb{1}[\hat y_i = y_i]$; recall of state $S$: $\frac{|\{i : \hat y_i = y_i = S\}|}{|\{i : y_i = S\}|}$.

## Computational representation

The script implements the propensity window and its profile version. **All data are invented**: the propensity table has invented magnitudes, with directions taken from the residue preferences above;[^berg] the protein, its observed string and its homologs are made up to show the mechanism, not to measure real accuracy.

```python
import math
from collections import Counter

AA = "ACDEFGHIKLMNPQRSTVWY"
# Invented propensities: directions follow textbook residue preferences, magnitudes are made up
FAVOURED = {"H": "AELM", "E": "VIYFW", "C": "GPNDS"}
DISFAVOURED = {"H": "PGVITSDN", "E": "PGDNE", "C": "VILF"}
PROP = {s: {a: 1.5 if a in FAVOURED[s] else 0.6 if a in DISFAVOURED[s] else 1.0 for a in AA} for s in "HEC"}


def predict(profile: list[dict[str, float]], half: int = 2) -> str:
    """Per position, the state with the highest mean expected log-propensity over a window of 2*half+1."""
    out = []
    for i in range(len(profile)):
        window = profile[max(0, i - half): i + half + 1]
        score = {s: sum(f * math.log(PROP[s][a]) for col in window for a, f in col.items()) / len(window)
                 for s in "HEC"}
        out.append(max(score, key=score.get))
    return "".join(out)


def one_hot(seq: str) -> list[dict[str, float]]:
    """A single sequence as a profile: frequency 1 for the residue present."""
    return [{a: 1.0} for a in seq]


def q3(pred: str, obs: str) -> float:
    return sum(p == o for p, o in zip(pred, obs)) / len(obs)


def recall(pred: str, obs: str) -> dict[str, float]:
    """Fraction of residues of each observed state that are predicted correctly."""
    return {s: round(sum(p == o == s for p, o in zip(pred, obs)) / obs.count(s), 2) for s in "HEC"}


QUERY = "MSNPEKLRQTWEKAQGNPDGKTRVEYDGSGRYTVKVNGSK"      # invented protein
OBS = "CCCHHHHHHHHHHHHCCCCCEEEEEECCCCEEEEEECCCC"        # invented observed (DSSP, 3-state) string
single = predict(one_hot(QUERY))
print("observed  ", OBS)
print("single    ", single, round(q3(single, OBS), 2), recall(single, OBS))
print("all coil   Q3 =", round(OBS.count("C") / len(OBS), 2))
```

```text
observed   CCCHHHHHHHHHHHHCCCCCEEEEEECCCCEEEEEECCCC
single     CCCCCHHEECCHHCCCCCCCCEEECCCCCCCEEEEECCCC 0.7 {'H': 0.33, 'E': 0.67, 'C': 1.0}
all coil   Q3 = 0.4
```

Q3 = 0.70 against a baseline of 0.40 looks respectable, yet the helix comes out fragmented (HHEECCHH) and only a third of its residues are recovered: the query's helix is full of residues the table rates as neutral (K, R, Q, T, W). Now the same scoring on a profile of the query and four invented homologs:

```python
HOMOLOGS = ["MSDPEELLKTAEEAMGSPNGKVTVEINGDGTYEVRIDGSE",     # invented homologs, aligned without gaps
            "MTNAEKALQLWEEALGNPDGEIRVTFDGNGKWTIKVNGTK",
            "MSNPEEMRKLAEKLQGDPSGRVEITYSGDGRITVEVNGSR",
            "MSDLEKLAQEWLKAQGNPEGKTRIEVDGSGKFTLKVDGNK"]


def column_profile(seqs: list[str]) -> list[dict[str, float]]:
    """Residue frequencies of each alignment column, gaps ignored."""
    prof = []
    for col in zip(*seqs):
        counts = Counter(a for a in col if a != "-")
        prof.append({a: n / sum(counts.values()) for a, n in counts.items()})
    return prof


profile = column_profile([QUERY] + HOMOLOGS)
with_profile = predict(profile)
print("profile   ", with_profile, round(q3(with_profile, OBS), 2), recall(with_profile, OBS))
print("column 10:", {a: round(f, 1) for a, f in profile[10].items()})
```

```text
profile    CCCCHHHHHHHHHHCCCCCCCEEEECCCCCCEEEECCCCC 0.85 {'H': 0.83, 'E': 0.67, 'C': 1.0}
column 10: {'W': 0.6, 'A': 0.4}
```

The helix becomes one segment and Q3 rises to 0.85. Column 10 (0-based, residue 11) shows why: the query has a neutral Trp where two homologs have a helix-favouring Ala. Real profiles come from PSI-BLAST as position-specific scores rather than raw frequencies,[^altschul] and real predictors learn their weights instead of using a fixed table, but the information source is the same.

## Worked example

> [!example] Scoring one position by hand (invented table, window of 5)
> Residue 7 of the query (`L`) has the window `EKLRQ` (positions 5 to 9). Log-propensities: $\log 1.5 = 0.405$, $\log 1.0 = 0$, $\log 0.6 = -0.511$.
> 1. **H.** E and L favoured (0.405 each), K, R, Q neutral: $\sigma_H = 0.81 / 5 = 0.162$.
> 2. **E.** E disfavoured ($-0.511$), the others neutral: $\sigma_E = -0.102$.
> 3. **C.** L disfavoured ($-0.511$), the others neutral: $\sigma_C = -0.102$.
> 4. **Decision.** H wins, as observed.
> 5. **One position further.** Residue 8 (`R`, window `KLRQT`) loses the favoured E and gains T, disfavoured for helices: $\sigma_H = (0.405 - 0.511)/5 = -0.021$. All five residues are neutral for E, so $\sigma_E = 0$, and $\sigma_C = -0.102$ (L). E wins: a strand call inside the helix, the HHEE fragment of the single-sequence run. The profile repairs it because the homologs put A, L or E in several of these columns.

## Common misconceptions

> [!warning] "77 % accuracy means 77 % of helices are found"
> Q3 is a per-residue average over all states. It can hide a poor strand recall behind a large, well-predicted coil class, and it says nothing about segments. Report per-state recall and look at the strings.

> [!warning] "The prediction comes from the query sequence alone"
> Profile-based predictors get most of their information from homologs found by a database search.[^rost][^jones] For an orphan sequence with no homologs, expect lower accuracy; the result also changes with the database used for the search.

> [!warning] "A residue's state is written in its amino acid"
> Preferences are statistical: VDLLKN is a helix in one protein and a strand in another.[^berg] Even perfect knowledge of the local sequence leaves residues that only tertiary contacts decide.

> [!warning] "Coil means disordered"
> C groups well-defined turns and loops with genuinely flexible regions. Disorder is a separate prediction problem ([[Intrinsically Disordered Region]]).

## Exercises

> [!question] Exercise 1 (L2)
> Observed `HHHHHHCCCEEEEECC`, predicted `HHHCHHCCCCCEEECC`. Compute Q3, the recall of each state and the all-coil baseline. Which state is predicted worst?

> [!success]- Solution
> 16 residues. Correct: positions 1-3 (H), 5-6 (H), 7-9 (C), 12-14 (E), 15-16 (C): 13, so Q3 = 13/16 = 0.81. Recall H: 5/6 = 0.83 (position 4 missed); E: 3/5 = 0.6 (positions 10-11 missed); C: 5/5 = 1.0. Baseline: 5/16 = 0.31. Strands are worst, and the helix is split in two by a single coil residue, a segment error that Q3 barely penalizes.

> [!question] Exercise 2 (L2)
> Using the residue preferences of this note, predict which of these invented segments a propensity method would call helix, strand or coil, then name one reason each call could be wrong: `AEELLKKMAE`, `VTVYVKVIV`, `GNPDGS`.

> [!success]- Solution
> `AEELLKKMAE`: helix (A, E, L, M are helix formers).[^berg] `VTVYVKVIV`: strand (β-branched and aromatic residues). `GNPDGS`: coil (turn formers). Each call can fail because tertiary contacts decide the state: a helix-favouring stretch can pair as a strand if the fold requires it, as the VDLLKN case shows,[^berg] and the strand segment could be a buried transmembrane or amphipathic helix in another context ([[Hydropathy Plot]]).

> [!question] Exercise 3 (L2)
> An alignment column contains only Gly and Pro; another alternates between Val/Ile and Lys/Glu at consecutive positions over seven columns; a third stretch of columns shows hydrophobic residues at positions $i$, $i + 3$, $i + 4$, $i + 7$. What does each pattern suggest?

> [!success]- Solution
> Gly/Pro conservation suggests a turn or loop (both are turn formers; Pro breaks helices).[^berg] Alternation with period 2 suggests a strand with one buried and one exposed face, since side chains alternate between the faces of a strand. Spacing 3-4 matches the 3.6-residue period of the α helix: an amphipathic helix with one hydrophobic face ([[Protein Secondary Structure]]). These are the signals a network reads from a profile.

> [!question] Exercise 4 (L3, Python)
> With `predict`, `one_hot`, `profile`, `q3`, `QUERY` and `OBS` from the code above, compute Q3 for windows of 1, 3, 5, 7 and 15 residues, for the single sequence and for the profile. Interpret.

> [!success]- Solution
> ```python
> for half in (0, 1, 2, 3, 7):
>     print(2 * half + 1, round(q3(predict(one_hot(QUERY), half), OBS), 2), round(q3(predict(profile, half), OBS), 2))
> ```
> ```text
> 1 0.75 0.78
> 3 0.75 0.85
> 5 0.7 0.85
> 7 0.62 0.75
> 15 0.35 0.53
> ```
> The profile beats the single sequence at every width. A plain average over a wide window blurs segments shorter than the window: with 15 residues, the 6-residue strands and the loops disappear. Methods that learn a weight for each window position avoid this, which is one reason neural networks replaced fixed averages. On invented data, these numbers illustrate the mechanism only.

> [!question] Exercise 5 (L3)
> A new predictor reports Q3 = 84 % on a test set drawn at random from the same PDB chains as its training set; an older one reports 78 % on proteins with no detectable homolog in its training set. Which number is more trustworthy, and how would you compare the two fairly?

> [!success]- Solution
> The 78 %. A random split puts close homologs of training proteins in the test set, so part of the 84 % is memory. A fair comparison runs both methods on the same test proteins, chosen to have no significant sequence similarity to either training set (split by cluster or family, [[Cross-Validation]]), with the same DSSP version and 8 → 3 reduction (the reduction alone moved PSIPRED between 76.5 % and 78.3 %[^jones]).

> [!question] Exercise 6 (M1, Python)
> A window network reads 15 positions with 21 features each (20 PSSM scores and one flag for positions beyond the chain ends), has 75 hidden units and 3 outputs (sizes chosen as an example). Count its parameters, and compare with the number of labelled residues in a training set of 2,000 chains of 250 residues. Why does a second network that reads only the first network's outputs need far fewer parameters?

> [!success]- Solution
> ```python
> w, per_position, hidden, states = 15, 21, 75, 3          # example sizes for a window network
> first = (w * per_position) * hidden + hidden + hidden * states + states
> print(w * per_position, first)
> ```
> ```text
> 315 23928
> ```
> 315 inputs and 23,928 weights and biases, against $2000 \times 250 = 500{,}000$ labelled residues: about 20 residues per parameter, enough to train without severe overfitting, provided that residues of the same protein, which are not independent, are kept in the same fold of the validation. A second network that reads 3 probabilities per position over the same window has $15 \times 3 = 45$ inputs (plus flags), so a few thousand parameters suffice: it only has to learn how states follow each other along the chain.

## Mastery checklist

- [ ] 1 Recognized: I can state the three-state prediction task, name the Chou-Fasman, PHD and PSIPRED generations and say what each adds.
- [ ] 2 Understood: I can explain why local preferences hit a limit, why homolog profiles help and how Q3 depends on labels and baselines.
- [ ] 3 Practiced: I implemented a window predictor on single sequences and profiles, and scored it with Q3 and per-state recall.
- [ ] 4 Applied: I ran a profile-based predictor on real proteins of known structure and compared its output with their DSSP strings and with an AlphaFold model.
- [ ] 5 Explained: I can teach the pitfalls of evaluation (homology leakage, segment errors, label noise) and how predicted 3D structures changed the question.

## References

[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of secondary structure: residues favouring helices, strands and turns, Pro as helix breaker, the VDLLKN sequence in two conformations.
[^chou]: [[Chou 1974 - Prediction of Protein Conformation]], Chou PY, Fasman GD, *Biochemistry* 13:222-245: conformational parameters from proteins of known structure, nucleation and extension rules.
[^rost]: [[Rost 1993 - Prediction of Protein Secondary Structure at Better than 70% Accuracy]], Rost B, Sander C, *Journal of Molecular Biology* 232:584-599: neural networks on multiple-alignment profiles, above 70 % accuracy.
[^jones]: [[Jones 1999 - Protein Secondary Structure Prediction Based on Position-Specific Scoring Matrices]], Jones DT, *Journal of Molecular Biology* 292:195-202: two-stage neural network on PSI-BLAST matrices, Q3 of 76.5 % to 78.3 % depending on the definition of observed secondary structure.
[^altschul]: [[Altschul 1997 - Gapped BLAST and PSI-BLAST - A New Generation of Protein Database Search Programs]], Altschul SF et al., *Nucleic Acids Research* 25:3389-3402: PSI-BLAST and its position-specific score matrix.
[^dssp]: [[Kabsch 1983 - Dictionary of Protein Secondary Structure]], Kabsch W, Sander C, *Biopolymers* 22:2577-2637: the eight DSSP states used as labels.
[^alphafold]: [[Jumper 2021 - Highly Accurate Protein Structure Prediction with AlphaFold]], Jumper J et al., *Nature* 596:583-589: structure prediction leveraging multiple sequence alignments.
[^afdb]: [[AlphaFold Protein Structure Database]]: models for more than 214 million sequences, with confidence colouring and predicted aligned error.
