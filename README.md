# Subprime Re-Orderability of Organized Block Stanley Decompositions (Murdock & Murdock 2019, Section 11) in Lean 4

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR_%234839-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4839)
[![Verify Lean 4](https://github.com/sntntHb/block-stanley-subprime-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/block-stanley-subprime-lean4/actions/workflows/verify.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25076049.svg)](https://doi.org/10.5281/zenodo.25076049)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) complete resolution of the **Section 11 subprimeness open problems** in James Murdock and Theodore Murdock, *Block Stanley Decompositions II. Greedy Algorithms, Applications, and Open Problems* (*Bulletin of the Iranian Mathematical Society* 45, 2019, pp. 127–172; `FORM-20628`).

## Main Theorems

Murdock & Murdock (Section 11, p. 44) asked whether non-subprime organized block decompositions exist in 3 dimensions for arbitrary $(\boldsymbol \pi, \boldsymbol \sigma) \in S_3 \times S_3$, or in arbitrary dimension $n \ge 1$ when $\boldsymbol \pi = \boldsymbol \sigma$ (having constructed a 4D counterexample in Example 11.6 with $\boldsymbol \pi \ne \boldsymbol \sigma$). We prove **no such counterexamples exist**, ruling out cycles of any length in $\Gamma(\mathcal D)$:

1. **All Dimensions $n \ge 1$, $\boldsymbol \pi = \boldsymbol \sigma$ (`BlockStanley.pi_pi_organized_always_subprime_reorderable`):** For every $n \ge 1$, every monomial ideal $I \subset K[x_1, \dots, x_n]$, and every permutation $\boldsymbol \pi \in S_n$, the $(\boldsymbol \pi, \boldsymbol \pi)$-organized block decomposition $\mathcal D$ always has an acyclic intersection graph $\Gamma(\mathcal D)$ (`pi_pi_gamma_acyclic`) and admits an explicit subprime re-ordering via the Master Lemma (`master_lemma`): $\mathbf a^u \preceq \mathbf b^v \implies \Phi_{\boldsymbol \pi}(B^u) >_{\mathrm{lex}} \Phi_{\boldsymbol \pi}(B^v)$.
2. **Dimension 3, All $(\boldsymbol \pi, \boldsymbol \sigma) \in S_3 \times S_3$ (`BlockStanley.dim3_pi_sigma_organized_always_subprime_reorderable`):** For $n = 3$, every monomial ideal $I \subset K[x_1, x_2, x_3]$, and every pair $(\boldsymbol \pi, \boldsymbol \sigma) \in S_3 \times S_3$ (even $\boldsymbol \pi \ne \boldsymbol \sigma$), the $(\boldsymbol \pi, \boldsymbol \sigma)$-organized block decomposition $\mathcal D$ always has an acyclic $\Gamma(\mathcal D)$ (`dim3_pi_sigma_gamma_acyclic`) and admits a subprime re-ordering — proved via the Zero First Coordinate Lemma (`zero_first_coord_lemma`) and the 2D Disjoint-Block Acyclicity Theorem (`dim2_disjoint_blocks_acyclic`).

## Files

- [`BlockStanleySubprime.lean`](BlockStanleySubprime.lean) — 1,514-line standalone pure Lean 4 (`Init`-only) formalization (all 7 main theorems audited to `[propext, Classical.choice, Quot.sound]` / `[propext, Quot.sound]`).
- [`verify_all.py`](verify_all.py) — portable stdlib-only verifier checking paper Examples 10.3, 10.5, 10.6, 11.6, 1,599 random $(\boldsymbol \pi, \boldsymbol \pi)$ ideals, and 5,400 3D $(\boldsymbol \pi, \boldsymbol \sigma)$ runs across all 36 pairs in $S_3 \times S_3$.
- [`REPORT.md`](REPORT.md) — full literature audit through Dec 2026, proof details, and axiom audit.

## Verification

```bash
lean BlockStanleySubprime.lean
python3 verify_all.py
```
