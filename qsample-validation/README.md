# QSample validation

This package reproduces the exact \(2\times4\) Ising benchmark and validates
the common-interface selective-phase compiler and the sequential FPAA theorem
used in the accompanying IEEE QCE 2026 paper.

The backend propagates the full state in `complex128` and evaluates the
explicit GQSP filter on the complete walk spectrum. It is a
**double-precision spectral reference**, not a gate-level simulation: a
documented canonical unitary completion fixes the off-clean signal dynamics,
and GQSP rotation angles are not synthesised.

All headline, figure and table errors come from approximate compiled
selective-phase FPAA. Ideal projectors are kept only as a labelled numerical
control.

## Documents

- `SPEC.md`: mathematical definitions
- `ASSUMPTIONS.md`: modelling assumptions
- `REPORT.md`: final residuals
- `REPRODUCIBILITY.md`: exact provenance

## Install and test

```bash
python -m pip install -e ".[test]" -c requirements-repro.txt
python -W error -m pytest
python -m ruff check .
```

## Reproduce the numerical results

```bash
PYTHONPATH=src python scripts/run_benchmark.py
PYTHONPATH=src python scripts/run_compiler_sweep.py
PYTHONPATH=src python scripts/run_end_to_end_sweep.py
MPLCONFIGDIR=/tmp/qsample-mpl PYTHONPATH=src python scripts/make_paper_outputs.py
```

The scripts write:

- `outputs/data/benchmark_chains.csv`: chain invariants and residuals
- `outputs/data/compiler_sweep.csv`: restricted compiler errors
- `outputs/data/end_to_end_sweep.csv`: compiled joint, reduced and TVD metrics,
  plus the ideal-projector control
- `outputs/data/benchmark_stages.csv`: compiled stage errors, compiler bounds,
  allocations and exact counts
- `outputs/figures/fig3_validation.{pdf,png}`
- `paper/table2_benchmark.tex` and `paper/captions.md`

## Publication build

`python scripts/build_publication.py` runs the full acceptance checks and rebuilds
the figures and the proceedings PDF. It needs `latexmk`, `pdflatex` and Poppler
`pdfinfo` on `PATH`, plus local copies of the manuscript files, which are not
included in this repository. It fails on test warnings, lint errors, broken
package requirements, numerical acceptance failures, LaTeX warnings or
page-count drift, and writes an audit with SHA-256 hashes to
`outputs/data/publication_audit.json`.
