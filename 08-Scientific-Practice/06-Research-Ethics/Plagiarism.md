---
aliases:
  - Self-Plagiarism
  - Text Recycling
  - Plagiat
  - Autoplagiat
tags:
  - type/concept
  - domain/scientific-practice
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Research Misconduct]]"
  - "[[Reference Management]]"
  - "[[Scientific Paper]]"
related:
  - "[[Research Integrity]]"
  - "[[Scientific Writing]]"
  - "[[Authorship]]"
  - "[[Software Release]]"
  - "[[Software License]]"
  - "[[Data License]]"
  - "[[Jaccard Index]]"
  - "[[K-mer]]"
  - "[[MinHash]]"
projects: []
sources:
  - "[[Office of Research Integrity]]"
  - "[[ALLEA European Code of Conduct for Research Integrity]]"
  - "[[Coursera Stanford - Writing in the Sciences]]"
  - "[[Committee on Publication Ethics]]"
  - "[[ICMJE Recommendations]]"
  - "[[The Turing Way]]"
  - "[[Citation File Format]]"
  - "[[Broder 1997 - On the Resemblance and Containment of Documents]]"
---

# Plagiarism

> [!abstract]
> Plagiarism is presenting someone else's words, ideas, figures, data or code as your own; reusing your own published work without saying so is self-plagiarism. The cure is simple: quote and cite, and respect the license of what you reuse.

## Definition

**Plagiarism** is the appropriation of another person's ideas, processes, results or words without giving appropriate credit.[^ori] It is one of the three components of [[Research Misconduct]], with fabrication and falsification, in the US definition and in the European code.[^ori][^allea] The European code also lists, among unacceptable practices, re-publishing substantial parts of one's own earlier publications without acknowledging or citing them: **self-plagiarism**.[^allea]

## Why it matters

- **Methods sections tempt copying.** The same pipeline is described in paper after paper; reusing a paragraph from someone else's methods without quotation and citation is plagiarism, however technical the text.
- **Code is copied daily.** Functions from GitHub, snippets from forums, notebooks from colleagues: each comes with an author and usually a license. Copying without credit, or against the license, is plagiarism or infringement ([[Software License]]).
- **AI writing tools** produce text whose origin you cannot see; the author still answers for it.[^icmje]
- **Same mathematics as sequences.** Plagiarism detectors compare overlapping word $n$-grams, as genome tools compare [[K-mer|k-mers]] ([[Jaccard Index]]).

## Core (L2)

### What can be plagiarized

| Object | Plagiarism | Correct reuse |
|---|---|---|
| Words | Copying sentences without quotation marks, or with minor edits | Quote and cite, or rewrite in your own words and structure and cite |
| Ideas, methods, results | Presenting another group's hypothesis, method or finding as yours | Cite the source of the idea, even when your wording is original |
| Figures and images | Reproducing or redrawing a published figure without credit | Cite, and reuse only under an open license or with permission |
| Data | Using someone's dataset as if you produced it | Cite the dataset (accession, DOI) and respect its license ([[Data License]]) |
| Code | Copying functions or pipelines without credit | Keep the license and copyright notice, cite the software ([[Software Release]]) |
| Your own work | Republishing your published text, figures or data as new | Cite your earlier paper and check the journal's policy |

Citing a source does not make verbatim copying acceptable: copied words need quotation marks as well as a citation.[^sciwrite] When a concern reaches a journal, editors follow COPE flowcharts, which start by asking the authors for an explanation; there are separate charts for submitted manuscripts, published articles and redundant (duplicate) publication.[^cope]

### Self-plagiarism and text recycling

Readers assume that a paper reports new work, and the rights to your published text may belong to the publisher. Re-publishing results as new (redundant publication) misleads them; it also double-counts evidence in [[Meta-Analysis|meta-analyses]]. Whether a short reused description of the same protocol is acceptable depends on the journal's policy; the safe rule is to cite the earlier paper and say that the description is reused.

### Citing and licensing reuse correctly

```mermaid
flowchart TD
    A["Something I did not just create:<br/>text, idea, figure, data, code"] --> B{"What is it?"}
    B -->|"exact words"| C["Quotation marks + citation"]
    B -->|"idea, method, result"| D["Own words + citation"]
    B -->|"figure or image"| E{"Open license<br/>(e.g. CC BY)?"}
    E -->|"yes"| F["Reuse with attribution<br/>as the license requires"]
    E -->|"no"| G["Ask the copyright holder,<br/>or cite without reproducing"]
    B -->|"code"| H{"License file?"}
    H -->|"yes"| I["Follow it: keep notices,<br/>cite the software"]
    H -->|"no"| J["All rights reserved:<br/>ask the author"]
```

- **Licenses are conditions.** Open licenses grant reuse under conditions, usually attribution; code or text without a license is not free to reuse, because default copyright applies.[^turing] A permissive license such as MIT asks you to keep the copyright and permission notice with the copied code.
- **Cite software like a paper.** A `CITATION.cff` file states how the authors want their software cited,[^cff] and archived releases carry a DOI ([[Software Release]]). Credit in a code comment is not enough for a paper that relies on the tool: cite it in the references.
- **AI-assisted text.** Journals following the ICMJE ask authors to disclose the use of AI tools at submission; a chatbot cannot be an author because it cannot take responsibility for the accuracy, integrity and originality of the work, so the human authors carry that responsibility.[^icmje]

## Advanced (L3)

- **How similarity checks work.** A document is reduced to its set of overlapping word sequences ("shingles"); two documents are compared by the **resemblance** (intersection over union) or the **containment** (fraction of one inside the other) of their sets, estimated from small random sketches.[^broder] Containment suits plagiarism, because a manuscript is compared with a much larger corpus. The same sketching idea became [[MinHash]] for genomes.
- **What the score cannot see.** Paraphrase, translation and stolen ideas have little or no $n$-gram overlap; standard phrases and reused methods inflate it. A score is a reason to read, not a verdict: COPE flowcharts leave the judgment to the editor.[^cope]
- **Code.** Renaming variables defeats word overlap but not token-level comparison, where every user-chosen name is replaced by a placeholder (toy below). Real code-similarity tools add normalization of formatting and structure.

## Mathematical representation

For a text $D$ split into words $w_1, \dots, w_m$, the set of word $n$-grams is $S_n(D) = \{(w_i, \dots, w_{i+n-1}) : 1 \le i \le m - n + 1\}$. For a suspect text $A$ and a source $B$:

$$
C_n(A, B) = \frac{\lvert S_n(A) \cap S_n(B) \rvert}{\lvert S_n(A) \rvert}, \qquad
J_n(A, B) = \frac{\lvert S_n(A) \cap S_n(B) \rvert}{\lvert S_n(A) \cup S_n(B) \rvert},
$$

the **containment** of $A$ in $B$ and their **resemblance** ([[Jaccard Index]]). Small $n$ matches common words between unrelated texts; large $n$ misses copies with small edits, because one changed word destroys the $n$ grams that contain it (exercise 3).

> [!tip] In plain words
> Cut both texts into overlapping $n$-word groups and count the shared ones. $C_n$ divides by the groups of the suspect text alone, so a short passage copied from a long book scores near 1; $J_n$ divides by the groups of both, and scores low.

## Computational representation

A toy containment detector on four invented texts. It flags overlap; it does not decide whether plagiarism occurred.

```python
import re

def word_ngrams(text: str, n: int = 3) -> set[tuple[str, ...]]:
    """Set of overlapping word n-grams ("shingles"), lower-cased, punctuation dropped."""
    words = re.findall(r"[a-z0-9]+", text.lower())
    return {tuple(words[i:i + n]) for i in range(len(words) - n + 1)}

def containment(a: str, b: str, n: int = 3) -> float:
    """Fraction of the n-grams of `a` that also occur in `b`."""
    sa, sb = word_ngrams(a, n), word_ngrams(b, n)
    return len(sa & sb) / len(sa) if sa else 0.0

# All four texts are invented.
source = ("Reads were trimmed with a sliding window of four bases and a minimum mean quality of twenty, "
          "then aligned to the reference genome with default parameters. Duplicate reads were marked "
          "and removed before variant calling.")
suspect = {
    "light edit": ("Reads were trimmed with a sliding window of four bases and a minimum mean quality of 20, "
                   "then mapped to the reference genome with default parameters. Duplicate reads were "
                   "marked and removed prior to variant calling."),
    "paraphrase": ("We removed low-quality read ends when the average quality over four consecutive bases "
                   "fell below twenty, aligned the trimmed reads to the reference, and discarded PCR "
                   "duplicates before calling variants."),
    "independent": ("Adapters were clipped and reads shorter than 36 bases were discarded. Alignment used "
                    "a splice-aware aligner, and reads were counted per gene in union mode."),
}
for label, text in suspect.items():
    print(f"{label:12s} {containment(text, source):.2f}")
```

```text
light edit   0.74
paraphrase   0.03
independent  0.00
```

For code, replace every user-chosen name by `ID` with Python's own tokenizer, then compare token $n$-grams:

```python
import builtins
import io
import keyword
import tokenize

def code_tokens(src: str) -> list[str]:
    """Python tokens with user-chosen names replaced by ID (keywords and builtins kept)."""
    out = []
    for tok in tokenize.generate_tokens(io.StringIO(src).readline):
        if tok.type == tokenize.NAME:
            keep = keyword.iskeyword(tok.string) or hasattr(builtins, tok.string)
            out.append(tok.string if keep else "ID")
        elif tok.type in (tokenize.OP, tokenize.NUMBER, tokenize.STRING):
            out.append(tok.string)
    return out

def token_containment(a: str, b: str, n: int = 4) -> float:
    ta, tb = code_tokens(a), code_tokens(b)
    ga = {tuple(ta[i:i + n]) for i in range(len(ta) - n + 1)}
    gb = {tuple(tb[i:i + n]) for i in range(len(tb) - n + 1)}
    return len(ga & gb) / len(ga)

original = '''
def gc_content(seq):
    gc = sum(1 for base in seq if base in "GC")
    return gc / len(seq)
'''
renamed = '''
def strong_fraction(dna):
    s = sum(1 for nt in dna if nt in "GC")
    return s / len(dna)
'''
rewritten = '''
def gc_content(seq):
    seq = seq.upper()
    return (seq.count("G") + seq.count("C")) / len(seq)
'''
print(code_tokens(renamed)[:12])
print(round(containment(renamed, original), 2), round(token_containment(renamed, original), 2))
print(round(containment(rewritten, original), 2), round(token_containment(rewritten, original), 2))
```

```text
['def', 'ID', '(', 'ID', ')', ':', 'ID', '=', 'sum', '(', '1', 'for']
0.12 1.0
0.14 0.24
```

## Worked example

> [!example] Reading the toy scores
> 1. **Light edit, 0.74.** Three words changed ("20", "mapped", "prior to") and three quarters of the 3-grams survive. This is copying with cosmetic edits: plagiarism unless quoted and cited.
> 2. **Paraphrase, 0.03.** Almost no shared 3-grams, yet it describes the same method in the same order. If the source is not cited and the method is not standard, the idea is still borrowed: low score, possible plagiarism of ideas. If it is the authors' own standard pipeline, citing their earlier paper is enough.
> 3. **Independent, 0.00.** Different method, different words.
> 4. **Code.** The renamed function shares only 12 % of its word 3-grams with the original but 100 % of its normalized token 4-grams: same code, new names. The rewritten function shares 24 %, from generic patterns such as `) / len ( seq )`: an independent implementation of the same formula is not plagiarism.

## Common misconceptions

> [!warning] "If I cite the source, I can copy its sentences"
> A citation credits the idea; copied words also need quotation marks.[^sciwrite] Otherwise the reader believes the wording is yours.

> [!warning] "My own published text is mine to reuse"
> Republishing it without citation is self-plagiarism in the European code,[^allea] and the copyright may belong to the publisher.

> [!warning] "Code on GitHub is free to copy"
> Public is not the same as licensed. Without a license, default copyright applies; with one, its conditions (notices, attribution, sometimes the same license for derived work) apply.[^turing]

> [!warning] "A low similarity score proves there is no plagiarism"
> Paraphrase, translation and borrowed ideas escape $n$-gram overlap (worked example, point 2). Similarity software screens; people judge.[^cope]

## Exercises

> [!question] Exercise 1 (L2)
> Plagiarism, self-plagiarism or correct reuse? (a) A figure from a CC BY paper is reproduced with "Reproduced from [12] under CC BY 4.0"; (b) a master's student pastes two paragraphs of a review into the introduction and cites the review at the end of the paragraph; (c) a researcher submits to a second journal a paper already published in a conference proceedings, unchanged and without mention; (d) a pipeline copies a function from an MIT-licensed repository, keeps the license header and cites the tool in the paper.

> [!success]- Solution
> (a) Correct reuse: the license allows it with attribution. (b) Plagiarism: verbatim text without quotation marks; the citation credits the source but hides that the words are copied. (c) Self-plagiarism (redundant publication). (d) Correct reuse.

> [!question] Exercise 2 (L2)
> Turn this invented copied sentence into (a) a correct quotation and (b) a correct paraphrase. Source (invented): Martin et al. (2021) wrote "Coverage below 10x is insufficient to call heterozygous variants reliably."

> [!success]- Solution
> (a) Martin et al. state that "coverage below 10x is insufficient to call heterozygous variants reliably" [Martin 2021]. (b) Heterozygous calls need at least about tenfold coverage to be trusted [Martin 2021]. The paraphrase changes words and structure and keeps the citation, because the claim is still theirs.

> [!question] Exercise 3 (L2, Python)
> Compute the containment of the three suspect texts in `source` for $n = 1$ to 5. Which $n$ separates copying from independent writing best, and why does $n = 1$ fail?

> [!success]- Solution
> ```python
> for n in range(1, 6):
>     print(n, [round(containment(t, source, n), 2) for t in suspect.values()])
> # 1 [0.9, 0.5, 0.23]
> # 2 [0.79, 0.07, 0.04]
> # 3 [0.74, 0.03, 0.0]
> # 4 [0.7, 0.0, 0.0]
> # 5 [0.66, 0.0, 0.0]
> ```
>
> With $n = 1$, common words ("the", "reads", "were") give the paraphrase 0.50 and the independent text 0.23. From $n = 3$, unrelated texts share almost nothing, while the light edit keeps 0.66 to 0.74. Larger $n$ slowly erodes the score of the edited copy, since each changed word destroys up to $n$ $n$-grams: 3 to 5 is the useful range, as $k$ in [[K-mer|k-mer]] comparison is chosen long enough to be specific but short enough to survive mutations.

> [!question] Exercise 4 (L3, Python)
> Why does `token_containment` keep `sum` and `len` but replace `seq`? Then add a docstring to `renamed` and predict, before running the code, how the containment changes in each direction.

> [!success]- Solution
> Builtins and keywords carry the structure of the code; user-chosen names are the cheapest thing to change, so they are normalized.
>
> ```python
> documented = renamed.replace("):\n", '):\n    """Fraction of strong bases."""\n', 1)
> print(round(token_containment(original, documented), 2), round(token_containment(documented, original), 2))
> # 0.88 0.84
> ```
>
> The docstring becomes one string token inserted between `:` and the first `ID`. The $n - 1 = 3$ token 4-grams of the original that span that point disappear: 21 of its 24 remain (0.88). The copy gains the 4 new 4-grams that contain the string, so 21 of its 25 are shared (0.84): containment is asymmetric ([[Jaccard Index]]). One inserted token destroys $n - 1$ $n$-grams, exactly as one inserted base destroys $k - 1$ k-mers of a sequence. A real detector would also drop docstrings and comments before comparing.

> [!question] Exercise 5 (L3)
> You copy a 40-line function from an MIT-licensed repository into a Lab project, adapt it, and use it in a paper's analysis. List what you must do in the code, in the repository and in the paper.

> [!success]- Solution
> In the code: keep the original copyright line and MIT permission notice with the copied function and note what you changed. In the repository: mention the third-party code and its license in the README or a notices file, and check that your own project license is compatible ([[Software License]]). In the paper: cite the original software in the references (its `CITATION.cff` gives the preferred citation),[^cff] and describe your modification in the methods. Credit and license compliance are separate duties: one is integrity, the other law.[^turing]

## Mastery checklist

- [ ] 1 Recognized: I can define plagiarism and self-plagiarism and list what can be plagiarized (words, ideas, figures, data, code).
- [ ] 2 Understood: I can explain why citation without quotation marks is still plagiarism, and why public code is not automatically reusable.
- [ ] 3 Practiced: I can quote, paraphrase and cite correctly, and compute $n$-gram containment between texts or code.
- [ ] 4 Applied: my reports and Lab repositories credit every reused text, figure and piece of code, with licenses respected and software cited.
- [ ] 5 Explained: I can explain how similarity checking works, what it misses, and why the final judgment belongs to people.

## References

[^ori]: [[Office of Research Integrity]], definition of plagiarism within research misconduct (42 CFR Part 93).
[^allea]: [[ALLEA European Code of Conduct for Research Integrity]], revised edition 2023, violations of research integrity (plagiarism; self-plagiarism among other unacceptable practices).
[^sciwrite]: [[Coursera Stanford - Writing in the Sciences]], publication module (plagiarism).
[^cope]: [[Committee on Publication Ethics]], flowcharts on suspected plagiarism and redundant publication.
[^icmje]: [[ICMJE Recommendations]], use of AI by authors.
[^turing]: [[The Turing Way]], guide for project design (licensing).
[^cff]: [[Citation File Format]], schema 1.2.0.
[^broder]: [[Broder 1997 - On the Resemblance and Containment of Documents]], definitions of resemblance and containment.
