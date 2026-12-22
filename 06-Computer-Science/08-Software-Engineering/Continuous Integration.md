---
aliases:
  - CI
  - GitHub Actions
  - CI Pipeline
  - Intégration continue
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
mastery: 0
prerequisites:
  - "[[Version Control]]"
  - "[[Static Analysis]]"
  - "[[Unit Testing]]"
  - "[[Dependency Management]]"
related:
  - "[[Numerical Testing]]"
  - "[[Property-Based Testing]]"
  - "[[Software Release]]"
  - "[[Pipeline Testing]]"
projects:
  - "[[Bioinformatics Lab]]"
  - "[[01-dna-engine]]"
sources:
  - "[[MIT - The Missing Semester of Your CS Education]]"
  - "[[uv]]"
  - "[[The Turing Way]]"
  - "[[Wilson 2017 - Good Enough Practices in Scientific Computing]]"
---

# Continuous Integration

> [!abstract]
> Review note: on every push and pull request, a fresh machine installs the project from its lockfile and runs the formatter check, the linter, the type checker and the tests on small bundled data; a red result blocks the merge.

## Definition

**Continuous integration** (CI) runs a project's checks automatically on every change pushed to the shared repository, so that formatting, lint, type and test failures appear before the change is merged; formatters, linters, tests and type checks are the usual content of a CI run.[^missing] In the [[Bioinformatics Lab]] the CI service is **GitHub Actions**: a workflow file in `.github/workflows/` lists jobs and their steps, and uv provides an official setup action for it.[^uvgh]

## Why it matters

The checks of [[Static Analysis]] and [[Unit Testing]] only protect the code if they run; CI runs them on every change, on a clean machine. A fresh install from `uv.lock` proves that the project installs from what is in the repository, not from a forgotten package on someone's laptop ([[Dependency Management]]); this is the first step of computational [[Reproducibility]].[^turing] A green check on the pull request is the Lab's merge condition ([[Version Control]]).

## Core (L2)

### The Lab workflow

`.github/workflows/ci.yml`:

```yaml
name: CI
on:
  push:
  pull_request:
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5      # repository content first
      - uses: astral-sh/setup-uv@v7    # then uv; check current major versions in the uv guide
      - run: uv sync --locked
      - run: uv run ruff format --check .
      - run: uv run ruff check .
      - run: uv run mypy src
      - run: uv run pytest -q
```

The uv guide for GitHub Actions recommends the `astral-sh/setup-uv` action, which installs uv and caches its downloads; `actions/checkout` must run before it when the job needs the repository, and the project is then installed with `uv sync --locked` and tested with `uv run pytest`.[^uvgh] To test several Python versions, a job matrix passes the version to `setup-uv`, which then overrides `.python-version`.[^uvgh] Each step is an ordinary command: the job fails at the first non-zero exit status. Run the same commands locally before pushing, so that CI confirms rather than discovers: on a toy `dna-engine` package (uv 0.11.32, Ruff 0.17.8, mypy 2.5.0, pytest 9.2.0) the last four steps printed `4 files already formatted`, `All checks passed!`, `Success: no issues found in 2 source files` and `2 passed in 0.01s`.

> [!tip] A YAML trap
> Read with PyYAML 6.0.3, the key `on` of this file becomes the boolean `True`. GitHub reads the workflow correctly, but a script that inspects workflow files with PyYAML must look up `True`, not `"on"`.

### Small bundled test data

CI runs on every push, so tests must be fast, offline and deterministic. Real FASTQ or BAM files are large, and version control is not designed for large files.[^wilson17] The Lab therefore bundles tiny invented files in `tests/data/` (a few records exercising the edge cases) and keeps large real datasets outside the repository. Slow checks (statistical tests of [[Numerical Testing]], long [[Property-Based Testing]] runs, [[Benchmarking]]) go in a scheduled job, so that the per-push run stays within minutes. A test can enforce the data budget:

```python
from pathlib import Path

DATA = Path("tests/data")   # pytest runs from the repository root


def test_bundled_data_stays_small() -> None:
    total = sum(p.stat().st_size for p in DATA.rglob("*") if p.is_file())
    assert total < 1_000_000, f"tests/data is {total} bytes; keep test data under 1 MB"
```

## Worked example

> [!example] A red build that found a real problem
> A contributor adds `numpy>=2` to `[project].dependencies` in `pyproject.toml` and pushes without running `uv lock`. The first step fails:
>
> ```text
> $ uv sync --locked
> error: The lockfile at `uv.lock` needs to be updated, but `--locked` was provided.
>
> hint: To update the lockfile, run `uv lock`.
> ```
>
> Without `--locked`, CI would resolve its own versions and test an environment the repository does not record. Fix: `uv lock` (or `uv add numpy`, which updates both files), commit `uv.lock`, push.

## Common misconceptions

> [!warning] "CI is green, so the code is correct"
> CI proves that the checks you wrote pass on a clean machine. It says nothing about cases no test covers; the quality of the tests ([[Unit Testing]], [[Numerical Testing]]) sets the value of the green mark.

> [!warning] "CI replaces running the tests locally"
> A push-and-wait loop of several minutes per typo is slower than running the same commands locally in seconds. CI is the referee, not the development loop.

## Exercises

> [!question] Exercise 1 (L2)
> The step `uv run mypy src` fails in CI but passed on your laptop. List three plausible causes.

> [!success]- Solution
> A different mypy version (your environment was not synced with `uv.lock`); a file present locally but not committed (CI sees only the repository); a type stub or optional dependency installed by hand on your machine but not declared. `uv sync --locked` locally reproduces the CI environment.

> [!question] Exercise 2 (L2)
> Extend the workflow to run the tests on Python 3.13 and 3.14.

> [!success]- Solution
> Add a matrix and pass the version to `setup-uv`, which overrides `.python-version`:[^uvgh]
>
> ```yaml
>     strategy:
>       matrix:
>         python-version: ["3.13", "3.14"]
>     steps:
>       - uses: actions/checkout@v5
>       - uses: astral-sh/setup-uv@v7
>         with:
>           python-version: ${{ matrix.python-version }}
> ```
>
> `strategy` goes under the job, next to `runs-on`; the other steps are unchanged and the job runs twice.

> [!question] Exercise 3 (L2)
> A colleague wants CI to download 2 GB of reads from a public archive to "test on real data". What do you propose instead, and where does the real-data run belong?

> [!success]- Solution
> Keep per-push CI fast and offline: put a few records with the interesting cases (or invented ones) in `tests/data/`. The real-data run is a scheduled or pre-release pipeline test with a cached download and documented expected outputs ([[Pipeline Testing]]).

## Mastery checklist

- [ ] 1 Recognized: I can say what CI runs, when, and where the workflow file lives.
- [ ] 2 Understood: I can explain why the install uses `--locked` and why test data must be small and bundled.
- [ ] 3 Practiced: I can write a GitHub Actions workflow with uv that runs format check, lint, mypy and pytest, with a Python matrix.
- [ ] 4 Applied: every Lab repository has a CI workflow whose green status is required before merging.
- [ ] 5 Explained: I can teach how to split fast per-push checks from slow scheduled ones and how to debug a CI-only failure.

## References

[^missing]: [[MIT - The Missing Semester of Your CS Education]], 2026 lecture "Code Quality": continuous integration running formatters, linters, tests and type checks.
[^uvgh]: [[uv]], guide "Using uv in GitHub Actions": the official `astral-sh/setup-uv` action (installs uv, caching), `actions/checkout` before `setup-uv`, `uv sync --locked` then `uv run pytest`, Python version set through `setup-uv` in a matrix.
[^turing]: [[The Turing Way]], guide for reproducible research: continuous integration as part of reproducible research; chapter not verified.
[^wilson17]: [[Wilson 2017 - Good Enough Practices in Scientific Computing]], "What not to put under version control": version control systems are not designed for large files.
