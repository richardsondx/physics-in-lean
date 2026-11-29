<p align="center">
  <img src="docs/logo.png" alt="Physics in Lean logo" width="120">
</p>

# Physics in Lean

Lean libraries for spacetime, curvature, and PDE. They build the layer Mathlib is missing. With that layer, we can state the great open problems of physics precisely.

Mathlib can describe smooth shapes and positive definite geometry. It cannot yet describe spacetime, where one direction behaves like time and three behave like space. It cannot yet state the Einstein equations, or the function spaces PDE proofs use on curved space.

Physics in Lean builds that missing layer, then the statements of the great problems that stand on it.

## Quickstart

Try the floor library first. The QM pilot also has code today.

```bash
git clone https://github.com/richardsondx/lean-geometry-pde
cd lean-geometry-pde/lean-phase1
lake build
```

Check what Mathlib already has:

```bash
lake env lean Audit/MathlibInventory.lean
```

It prints 33 `#check` results for names that exist, and 10 commented-out lines for names that do not. Exit 0, no sorry.

Baseline: Mathlib v4.36.0. Signature lock: (p, q) = (pluses, minuses); Lorentzian (3, 1), Riemannian (n, 0).

See it working: the 2-sphere test in [lean-geometry-pde](https://github.com/richardsondx/lean-geometry-pde) checks Ricci equals the metric and scalar curvature is 2. Lean verifies it. That repo has pictures, video, and interactive 3D.

## The libraries

| Library | Scope | Status |
| --- | --- | --- |
| [lean-geometry-pde](https://github.com/richardsondx/lean-geometry-pde) | The floor: pseudo-Riemannian metrics and curvature for any signature, Sobolev spaces on manifolds, energy estimates for the wave equation | Active. 26 of 48 checklist items done. |
| [lean-quantum-mechanics](https://github.com/richardsondx/lean-quantum-mechanics) | Quantum mechanics, Tier 1 pilot: abstract finite-dimensional floor, Hermitian observables, unitary evolution, Born probabilities, six theorems, no axioms | DONE Tier 1, 28 Nov 2026. Unbounded operators, hydrogen spectrum, and Mathlib integration stay open. |
| [lean-kerr-wave-decay](https://github.com/richardsondx/lean-kerr-wave-decay) | Linear wave decay on Kerr and Schwarzschild black holes: energy estimates, Morawetz, redshift, trapping | Statement and gap map done. All 7 files live on main. |
| [lean-kerr-metric](https://github.com/richardsondx/lean-kerr-metric) | Lists what Lean needs to build the Kerr metric in Lorentzian signature | Map done. Judge: DONE. |
| [lean-kerr-stability](https://github.com/richardsondx/lean-kerr-stability) | States the nonlinear stability of Kerr black holes in Lean. The proof stays open. | Statement done. Judge: DONE. |
| Yang-Mills and QFT | Gauge theory, Wightman and Osterwalder–Schrader axioms, sharing the lean-geometry-pde floor | Running now. A statement run plus 4 tracks: gauge theory on R^4, OS reconstruction, the phi4_3 gap, and PPhi2 construction. |
| [lean-mass-gap](https://github.com/richardsondx/lean-mass-gap) | States the Yang-Mills mass gap and lists its gaps. The mass gap stays open. | Map and statement done. Judge: DONE. |
| [PPhi2](https://github.com/richardsondx/mathematical-verification) | Builds the P(phi)_2 quantum field theory in Lean | Finite version proved. Full construction open. Lives in richardsondx/mathematical-verification. |

## The rules

- Every item needs Lean exit 0, no sorry, and only three axioms: propext, Classical.choice, Quot.sound.
- A definition with no theorem is a definition. We label a theorem about algebra as algebra.
- We claim no proof unless Lean checks it. Each library's gap file lists every hypothesis with no Lean proof. For each one, it names the paper and theorem that prove it in mathematics. If no paper proves it, the file says `open`.

## What we do not claim

The full Kerr stability proof and the Yang-Mills mass gap are open problems. This program builds the floor those proofs would stand on, and states the problems with their gaps named.

The Kerr stability and mass gap rows above are statements and maps. They prove neither result.

Quantum mechanics here is a Tier 1 pilot. It does not cover full QM. Unbounded operators, the hydrogen spectrum, and Mathlib integration stay open.

PPhi2 has only its finite version proved. The full construction stays open.

## Status

Updated 29 Nov 2026. QM pilot done Tier 1, 28 Nov 2026. Each library tracks its own checklist; the floor is at 26 of 48 ([docs/CHECKLIST.md](https://github.com/richardsondx/lean-geometry-pde/blob/main/docs/CHECKLIST.md)). All 7 lean-kerr-wave-decay files are live on main. Yang-Mills is running now, with a statement run plus 4 tracks.

## Author

Richardson Dackam, independent researcher, Toronto, Canada.
LinkedIn: https://linkedin.com/in/richardsondx
X: https://x.com/RichardsonDx

## License

MIT. See LICENSE.