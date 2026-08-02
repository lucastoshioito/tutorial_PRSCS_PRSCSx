# PRS-CS and PRS-CSx

Practical notes and reusable command templates for calculating polygenic scores with PRS-CS and PRS-CSx.

Read the formatted tutorial at [lucastoshioito.github.io/tutorial_PRSCS_PRSCSx](https://lucastoshioito.github.io/tutorial_PRSCS_PRSCSx/).

## Quick start

The website explains each step and the example scripts provide a compact starting point for an analysis:

- [`examples/run_prscs.sh`](examples/run_prscs.sh) — single-population PRS-CS template
- [`examples/run_prscsx.sh`](examples/run_prscsx.sh) — two-population PRS-CSx template

Edit the paths and sample sizes before running either script. Both templates test chromosome 22 by default; change the `CHROMOSOMES` array only after that test succeeds.

## Repository structure

- `index.qmd`, `prscs.qmd`, and `prscsx.qmd` are the maintained Quarto tutorial pages.
- `examples/` contains copy-and-edit shell templates.
- `legacy/prscs_2023.md` and `legacy/prscsx_2023.md` preserve the earlier Markdown versions.
