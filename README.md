# Resolution of Conjecture 7 (Ladas–Lugo–Palladino, 2012)

[![unsolved-science PR #5026](https://img.shields.io/badge/unsolved--science-PR%20%235026-blue)](https://github.com/Okidoki9903/unsolved-science/pull/5026) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25543094.svg)](https://doi.org/10.5281/zenodo.25543094)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue.svg)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![unsolved-science](https://img.shields.io/badge/unsolved--science-FORM--20501-informational.svg)](https://github.com/Okidoki9903/unsolved-science)

This directory contains a complete, standalone, machine-checked Lean 4 resolution of **Conjecture 7** (Camouzis–Ladas Special Case #70) from:

> G. Ladas, G. Lugo, and F. J. Palladino, *"Open problems and conjectures on rational systems in three dimensions"*, *Sarajevo Journal of Mathematics*, Vol. 8 (21), No. 2 (2012), pp. 311–321 (DOI: `10.5644/SJM.08.2.11`).

## Problem Statement

Consider the third-order rational difference equation (Eq. (11) in Ladas–Lugo–Palladino 2012):

$$z_{n+1} = \frac{\alpha + z_n}{C z_{n-1} + z_{n-2}}, \qquad n = 0, 1, 2, \dots$$

with positive parameters $`\alpha > 0`$, $`C > 0`$, and nonnegative initial conditions such that the denominators are never zero. **Conjecture 7** asks to prove that this equation has unbounded solutions in some range of the parameters. As noted in Ladas–Lugo–Palladino (2012, p. 315), this was the last remaining special case of the 225 third-order rational difference equations in Camouzis–Ladas (2007) whose boundedness character had not been established.

## Main Result

We prove constructively over any Archimedean linearly ordered field $`K`$ (in particular $`K = \mathbb{R}`$ or $`K = \mathbb{Q}`$) that for every pair of positive parameters $`(\alpha, C)`$ in the open two-dimensional region

$$C \ge 12, \qquad 0 < \alpha C^4 \le \frac{1}{10000},$$

there exist explicit strictly positive initial conditions $`z_0, z_1, z_2 > 0`$ whose solution $`(z_n)_{n \ge 0}`$ remains strictly positive for all $`n \ge 0`$ (hence all denominators $`C z_{n+1} + z_n`$ are strictly positive) and is unbounded above:

$$\forall M \in K,\ \exists n \in \mathbb{N},\ z_n > M.$$

In particular, `Conjecture7.conjecture7_exists_params` exhibits the explicit witness $`C = 12`$, $`\alpha = 1 / 300000000`$ in every Archimedean linearly ordered field $`K`$.

## Files

- `Conjecture7Unbounded.lean`: Self-contained Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) formalization.
- `lean-toolchain`: Pins `leanprover/lean4:v4.36.0`.
- `verify_all.py`: Portable stdlib-only verification script (static audit, Lean compilation and axiom check, and 120-digit `Decimal` trajectory verification).
- `REPORT.md`: Detailed mathematical proof summary, literature check, and verification metrics.

## Verification

Run:

```bash
python verify_all.py
```

Expected output ends with `ALL CHECKS PASSED`.

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25543094](https://doi.org/10.5281/zenodo.25543094)
- **Concept DOI (all versions):** [10.5281/zenodo.25543093](https://doi.org/10.5281/zenodo.25543093)
- **Zenodo Record:** https://zenodo.org/record/25543094
