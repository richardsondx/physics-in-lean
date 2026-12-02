<p align="center">
  <img src="docs/logo.png" alt="Physics in Lean logo" width="120">
</p>

# Physics in Lean

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)


Physics in Lean puts physics into Lean 4. It builds the libraries physics needs. Lean checks every definition. It starts with the geometry layer Mathlib lacks. Then it states the great problems of mathematical physics that stand on that layer.

This repo holds the index only. It holds this README, the license, and the logo. No Lean code lives here. Each library lives in its own repo.

## Where it sits

| **UPSTREAM** · [Mathlib](https://github.com/leanprover-community/mathlib4) ↑ |
| --- |
| Mathlib gives the base: manifolds, analysis, and algebra. This program builds on that base. |
| **THIS PROGRAM** |
| The libraries below. The floor comes first. The rest state problems or build pilots. |
| **ADJACENT** · [Physlib](https://github.com/leanprover-community/physlib) → · [CSLib](https://github.com/leanprover/cslib) → |
| Physlib is the community physics library in Lean. CSLib is the community computer science library in Lean. This program is separate from both. It builds the Lorentzian geometry layer under the Einstein equations. |

## What Lean has checked

- The floor is at 46 of 48 checklist items. The audit lists 33 names Mathlib has, 9 it lacks, and 1 satellite.
- The 2-sphere test checks scalar curvature equals 2 at one point of one chart. It uses coordinate parts. It is a first check, with no global manifold proof attached. ([SphereTest.lean](https://github.com/richardsondx/lean-geometry-pde/blob/main/lean-phase1/PseudoRiemannian/SphereTest.lean))
- Quantum mechanics proves six theorems with no axioms. The six are prob_nonneg, unitary_preserves_normSq, expectation_conj, eigenvalue_weighted_conj, eigen_orthogonal_weighted, and evolve_normSq. They cover Born probabilities, unitary evolution, and Hermitian observables in finite dimensions.
- Kerr wave decay states 13 theorems in Wave/DecayStatement-v07.lean. Lean exits 0. No sorry appears. Axioms stay inside the three allowed.
- Wightman axioms and Osterwalder-Schrader axioms are stated. The mass gap is defined. No judge pass has agreed on those axioms yet. The only mass-gap judge DONE is 25 Nov 2026, on the two-state toy file MassGap.lean.

## Quickstart

Install Lean through elan first. See the Lean quickstart: https://lean-lang.org/lean4/doc/quickstart.html

Try the floor library first:

```bash
git clone https://github.com/richardsondx/lean-geometry-pde
cd lean-geometry-pde/lean-phase1
lake exe cache get
lake build
```

Check what Mathlib already has:

```bash
lake env lean Audit/MathlibInventory.lean
```

It prints 33 `#check` results for names that exist, and 10 commented-out lines for names that do not. Exit 0, no sorry.

Baseline: Mathlib v4.36.0. Signature lock: (p, q) = (pluses, minuses); Lorentzian (3, 1), Riemannian (n, 0).

## The libraries

| Library | Scope | Status |
| --- | --- | --- |
| [lean-geometry-pde](https://github.com/richardsondx/lean-geometry-pde) | The floor: Lorentzian metrics and curvature, Sobolev spaces, wave energy estimates | Built in part. 46 of 48 done. |
| [lean-quantum-mechanics](https://github.com/richardsondx/lean-quantum-mechanics) | Finite-dimensional quantum mechanics: Hermitian observables, unitary evolution, Born rule | Tier 1 pilot done, 28 Nov 2026. Six theorems, no axioms. |
| [lean-kerr-wave-decay](https://github.com/richardsondx/lean-kerr-wave-decay) | Linear wave decay on Kerr and Schwarzschild black holes | Statement and gap map done. 13 theorems, exit 0. |
| [lean-kerr-metric](https://github.com/richardsondx/lean-kerr-metric) | What Lean needs to build the Kerr metric | Map done. Judge pass agreed. |
| [lean-kerr-stability](https://github.com/richardsondx/lean-kerr-stability) | The full Kerr stability statement | Statement done. Judge pass agreed. Proof open. |
| [lean-mass-gap](https://github.com/richardsondx/lean-mass-gap) | The Yang-Mills mass gap statement and its gaps | Map and statement done. Judge pass agreed. Proof open. |
| [Yang-Mills and QFT](https://github.com/richardsondx/lean-yang-mills) | Gauge theory, Wightman and Osterwalder-Schrader axioms | Full construction open. Continuum limit is the blocking step. |
| [lean-classical-mechanics](https://github.com/richardsondx/lean-classical-mechanics) | Classical mechanics: 1-D Lagrangian and Hamiltonian dynamics, symplectic form, angular momentum, rigid body | Tier 1 pilot done, 29 Nov 2026. 15 theorems. |
| [lean-thermodynamics-statmech](https://github.com/richardsondx/lean-thermodynamics-statmech) | Thermodynamics and statistical mechanics: Boltzmann weights, entropy, free energy, ideal gas law | Tier 1 pilot done, 29 Nov 2026. 27 theorems, no axioms. |
| [lean-fluid-dynamics](https://github.com/richardsondx/lean-fluid-dynamics) | Fluid dynamics: continuity, Euler, Navier-Stokes, Bernoulli split | Tier 1 pilot done, 29 Nov 2026. 49 theorems. |
| [lean-cosmology](https://github.com/richardsondx/lean-cosmology) | Cosmology: conformal time, distance duality, inflation | Tier 1 pilot done, 29 Nov 2026. 31 theorems, no axioms. Judge GAP on the fix-cycle envelope only, overrun accepted. |
| [lean-condensed-matter](https://github.com/richardsondx/lean-condensed-matter) | Condensed matter: lattice, phonon chain, two-band model, BCS gap, Ising pair, Chern number | Tier 1 pilot done, 29 Nov 2026. 25 new theorems. |
| [lean-standard-model](https://github.com/richardsondx/lean-standard-model) | Standard Model: gauge factors, Higgs, W and Z masses, photon, Yukawa masses, CKM matrix | Tier 1 pilot done, 29 Nov 2026. 66 theorems. |
| [lean-electromagnetism](https://github.com/richardsondx/lean-electromagnetism) | Electromagnetism: Maxwell equations, potentials, gauge invariance, wave speed | Tier 1 pilot done, 29 Nov 2026. 9 theorems. |
| [lean-gauge-vortices](https://github.com/richardsondx/lean-gauge-vortices) | Abelian Higgs vortices: Bogomolny identities, flux quantization, energy bound, Taubes statement | Tier 1 pilot done, 2 Dec 2026. 6 theorems, 2 statements. States the bench task lean-abelian-higgs-vortices. |
| [lean-einstein-vlasov](https://github.com/richardsondx/lean-einstein-vlasov) | Einstein-Vlasov: mass shell, redshift, Buchdahl bound and Rein-Rendall statements | Tier 1 pilot done, 2 Dec 2026. 14 theorems, 3 statements. |
| [lean-kerr-uniqueness](https://github.com/richardsondx/lean-kerr-uniqueness) | Kerr uniqueness statements, PC-000016, PC-000017, PC-000019 class, horizon algebra | Tier 1 pilot done, 2 Dec 2026. 17 theorems, 3 statements. |
| [lean-penrose-inequality](https://github.com/richardsondx/lean-penrose-inequality) | Penrose inequality: mass lower bound, Hawking mass, Schwarzschild saturation, PC-000023 statement | Tier 1 pilot done, 2 Dec 2026. 9 theorems, 2 statements. |
| [lean-fluid-regularity](https://github.com/richardsondx/lean-fluid-regularity) | Navier-Stokes regularity: energy inequality consequences, Serrin, CKN, and Liouville statements, PC-000713, PC-000717, PC-000726 class | Tier 1 pilot done, 2 Dec 2026. 12 theorems, 4 statements. |
| [lean-cosmic-censorship](https://github.com/richardsondx/lean-cosmic-censorship) | Cosmic censorship: weak and strong statements, Kerr bound, horizon algebra | Tier 1 pilot done, 2 Dec 2026. 17 theorems, 3 statements. |
| [lean-quantum-information](https://github.com/richardsondx/lean-quantum-information) | Quantum information: density matrices, von Neumann entropy, relative entropy, mutual information, fidelity | Tier 1 pilot done, 2 Dec 2026. 9 theorems, 3 statements. States the bench task lean-qi-fidelity-v2 class. |
| [lean-quantum-error-correction](https://github.com/richardsondx/lean-quantum-error-correction) | Quantum error correction: stabilizer formalism, code distance, Knill-Laflamme conditions | Tier 1 pilot done, 2 Dec 2026. 13 theorems, 3 statements. |
| [lean-bell-nonlocality](https://github.com/richardsondx/lean-bell-nonlocality) | Bell nonlocality: CHSH bound in the finite local class, GHZ sign pattern, Tsirelson statement | Tier 1 pilot done, 2 Dec 2026. 6 theorems, 2 statements. |
| [lean-linear-optics](https://github.com/richardsondx/lean-linear-optics) | Linear optics: beam splitter, phase shifter, Hong-Ou-Mandel effect | Tier 1 pilot done, 2 Dec 2026. 13 theorems, 2 statements. |
| [lean-quantum-foundations](https://github.com/richardsondx/lean-quantum-foundations) | Quantum foundations: contextuality, Kochen-Specker class, Peres-Mermin parity argument | Tier 1 pilot done, 2 Dec 2026. 3 theorems, 2 statements. |
| [lean-quantum-dynamics](https://github.com/richardsondx/lean-quantum-dynamics) | Quantum dynamics: adiabatic theorem class, spectral projections, leakage bound | Tier 1 pilot done, 2 Dec 2026. 7 theorems, 2 statements. States the bench task lean-adiabatic-theorem class. |
| [lean-stochastic-thermodynamics](https://github.com/richardsondx/lean-stochastic-thermodynamics) | Stochastic thermodynamics: entropy production, thermodynamic uncertainty relation | Tier 1 pilot done, 2 Dec 2026. 6 theorems, 2 statements. States the bench task lean-tur-steady-state class. |
| [lean-packing-optimization](https://github.com/richardsondx/lean-packing-optimization) | Sphere packing and kissing numbers: density algebra, Cohn-Elkies bound and tetrahedra packing statements | Tier 1 pilot done, 2 Dec 2026. 10 theorems, 4 statements. States the bench task kissing-numbers and tetrahedra-packing classes. |
| [lean-sphere-geometry-optimization](https://github.com/richardsondx/lean-sphere-geometry-optimization) | Sphere geometry optimization: Thomson problem, spherical codes, Tammes problem, recorded configuration energy | Tier 1 pilot done, 2 Dec 2026. 13 theorems, 3 statements. States the bench task tammes-spherical-codes, thomson-large-n, and thomson-optimality classes. |

"Map" means a list of gaps. It is a plan, with no proof attached. "Statement" means a Lean statement file. It proves no result on its own. "Judge pass agreed" means an independent check of the files agreed with the claim.

## Order of work

The floor comes first. Lorentzian metrics come next. Then the Einstein equations. Then the Kerr metric. Then linear wave decay. Then nonlinear stability. The mass gap needs gauge theory and the OS axioms first.

## The rules

- Every item needs Lean exit 0, no sorry, and only three axioms: propext, Classical.choice, Quot.sound.
- A definition with no theorem is a definition. We label a theorem about algebra as algebra.
- We claim no proof unless Lean checks it. Each gap file lists every hypothesis with no Lean proof. For each one, it names the paper and theorem that prove it in mathematics. If no paper proves it, the file says `open`.
- AI tools draft the Lean code. Lean checks every claim. An independent judge pass checks each claim against the files. A human approves each push.

## What we do not claim

The full Kerr stability proof and the Yang-Mills mass gap are open problems. This program builds the floor those proofs would stand on. It states the problems with their gaps named.

The Kerr stability and mass gap statements were written before the floor is complete. Their gap files name what is missing. They prove neither result.

Quantum mechanics here is a Tier 1 pilot. It covers finite-dimensional algebra only. Unbounded operators, the hydrogen spectrum, and Mathlib integration stay open.

PPhi2 has a finite 2-site model in Lean, rated Tier 0. The main construction statement is a definition only, never proved. It states the continuum OS axioms, a positive gap, and a unique vacuum. The full construction stays open.

## Status

Updated 2 Dec 2026.

- Two Wave 2 Group 2 expansion repos (the packing group) went live 2 Dec 2026: lean-packing-optimization, lean-sphere-geometry-optimization. Each is a Tier 1 pilot. Each states OpenRSI problem classes in Lean and proves its first recorded consequences. Counts: 10 and 13 theorems. Each passed an independent checker pass. Physics in Lean now holds 29 libraries. Their CI workflow files wait on the same token permission fix as the Wave 1 repos. The badges point at a workflow that is not on those repos yet.
- Seven Wave 2 Group 1 expansion repos (the quantum group) went live 2 Dec 2026: lean-quantum-information, lean-quantum-error-correction, lean-bell-nonlocality, lean-linear-optics, lean-quantum-foundations, lean-quantum-dynamics, lean-stochastic-thermodynamics. Each is a Tier 1 pilot. Each states one OpenRSI problem class in Lean and proves its first recorded consequences. Counts: 9, 13, 6, 13, 3, 7, and 6 theorems. Each passed an independent checker pass. Physics in Lean now holds 27 libraries. Their CI workflow files wait on the same token permission fix as the Wave 1 repos. The badges point at a workflow that is not on those repos yet.
- Six Wave 1 expansion repos went live 2 Dec 2026: lean-gauge-vortices, lean-einstein-vlasov, lean-kerr-uniqueness, lean-penrose-inequality, lean-fluid-regularity, lean-cosmic-censorship. Each is a Tier 1 pilot. Each states one OpenRSI problem class in Lean and proves its first recorded consequences. Counts: 6, 14, 17, 9, 12, and 17 theorems. Each passed an independent checker pass. Their CI workflow files wait on a token permission fix. The badges point at a workflow that is not on those repos yet.
- Floor: 46 of 48. QM Tier 1 done 28 Nov 2026. Kerr wave decay files live on main.
- Lean proves the Sobolev embedding, the Poincare inequality, and the trace theorem, 1 Dec 2026. The embedding maps H^1(R^3) into L^6 in closure form only. The Poincare inequality covers a bounded domain and the zero-trace subspace only. The trace theorem covers the unit cube face and smooth functions only. Lean also proves weighted spaces on the unit ball in R^3 only, 30 Nov 2026. Two items remain: RFC approval and the Mathlib merge.
- Lean proves the bridge identity H^1 = W^{1,2}, 1 Dec 2026. SobolevSlice exits 0 against the live carriers, standard axioms only. A judge pass agreed on pred-bridge-restore-thin-v02. The migration build on v4.36.0 also passes, 8 modules exit 0 with 0 warnings. The linter cleanup also passes on those 8 modules.
- Lean proves Kerr Ric = 0 on a regular exterior chart, r > r+, 30 Nov 2026. The chart excludes coordinate poles and the ring singularity. We pushed KerrMetric.lean to the floor repo on 30 Nov 2026.
- Three repos went live 29 Nov 2026: lean-kerr-metric, lean-kerr-stability, lean-mass-gap.
- Seven Tier 1 pilot repos went live 29 Nov 2026: lean-classical-mechanics, lean-thermodynamics-statmech, lean-fluid-dynamics, lean-cosmology, lean-condensed-matter, lean-standard-model, lean-electromagnetism. No Tier 1 pilot is left without a repo.
- Yang-Mills runs now. The statement file compiled with exit 0 on attempt 6, 29 Nov 2026. Attempt 4 failed with a type error. A VM reboot killed attempt 5. Attempt 6 ran 6,380 seconds. Its log shows no errors and no sorry. Its output file exists, dated 29 Nov 2026, 10:19 UTC. The gauge curvature file also compiled with exit 0. Its output file exists, dated 29 Nov 2026, 04:37 UTC. Exit 0 is a build fact only. The Opus 5.5 and Neon design verdicts still stand against the original statement file. A revised statement targets those reviews. It renames the spec, uses forall over the gauge group, and defines the gap as a spectral gap. Its compile started 29 Nov 2026, 12:37 UTC, and runs now. No judge pass has agreed on either version yet. Five VM restarts killed compiles: about 02:49, 04:40, 06:38, 08:31, and 12:35 UTC.
- Toolchains differ per repo today. QM, mass gap, and Kerr stability pin Lean v4.23.0. The floor tracks Mathlib v4.36.0. One shared toolchain is a next fix.
- No code has gone upstream to Mathlib yet. That step comes later.

## Prior work

Physlib is the community physics library in Lean. Mathlib has manifolds and positive definite geometry. This program adds the Lorentzian layer those libraries lack. That layer covers metrics with a time direction, curvature for any signature, and the function spaces PDE proofs need. The quantum mechanics audit records what Mathlib and PhysLean already have for quantum mechanics.

## What Physlib leaves open

Physlib is broad. It digitalizes results from physics into Lean 4. This program does not repeat that work. It builds the layer Physlib lacks. Checked live 29 Nov 2026.

🔴 Gap we build. 🟡 Same topic, different scope. 🟢 Physlib already covers it.

| Area | Physlib | Physics in Lean |
| --- | --- | --- |
| 🔴 Lorentzian metrics and curvature | Open PR #968, not in main | Floor, 46 of 48 done |
| 🔴 Sobolev spaces, wave energy | No folder in main | Floor, in progress |
| 🔴 Einstein equations on Mathlib | No core file, FLRW in Alpha | Floor first, then statement |
| 🔴 Kerr metric, wave decay, stability | No Kerr folder | Map done, 13 theorems, statement done |
| 🔴 Yang-Mills mass gap | No statement | Map and statement done |
| 🟡 Glimm-Jaffe and OS axioms | Axioms merged Nov 20, #2093 | OS axioms as assumed structures, toy work |
| 🟡 PPhi2 construction | Axioms only, no construction | Finite 2-site model, Tier 0 |
| 🟢 Finite QM, 6 theorems | Has QM, broader | Tier 1 pilot done 28 Nov |
| 🟡 Classical mechanics | Has Lagrangian, Hamiltonian, Poisson bracket | Tier 1 pilot done 29 Nov, 15 theorems |
| 🟡 Thermodynamics, statistical mechanics | Has thermodynamics, canonical ensemble | Tier 1 pilot done 29 Nov, 27 theorems, no axioms |
| 🟡 Fluid dynamics | Has Euler, Navier-Stokes, continuity | Tier 1 pilot done 29 Nov, 49 theorems |
| 🟡 Cosmology | Has FLRW, Friedmann | Tier 1 pilot done 29 Nov, 31 theorems, no axioms |
| 🟡 Condensed matter | Has band theory, crystal, tight binding | Tier 1 pilot done 29 Nov, 25 new theorems |
| 🟡 Electromagnetism | Has field strength, plane waves | Tier 1 pilot done 29 Nov, 9 theorems |
| 🟢 Standard Model, particle physics | Core strength | Tier 1 pilot done 29 Nov, 66 theorems |

No Physlib PR is exactly one of the items above. The closest are #2093, #968, and the open gravitation library #2132. The Lorentzian metric PR is still open. The gravitation library is still open, in Alpha.

## Coverage: us, Physlib, and the gap

The chart below has two panels. Each panel sorts its problems into the same three sets.

Panel one sorts the 50 OpenRSI-Physics bench problems.

- Physics in Lean covers: 9 problems (maxwell-equilibria, lean-abelian-higgs-vortices, lean-adiabatic-theorem, lean-tur-steady-state, kissing-numbers, tetrahedra-packing, tammes-spherical-codes, thomson-large-n, and thomson-optimality).
- Physlib covers: 22 problems.
- Neither covers: 19 problems. That set is the gap.

Panel two sorts the 678 OpenRSI-Physics Commons problems, one bar per field.

- Physics in Lean covers: 3 problems (PC-000007, PC-000008, and PC-000016). A landed library states each of these problems by id.
- Physlib covers: 352 problems. Physlib holds a library start for each of these problems' fields.
- Neither covers: 323 problems. That set is the gap.

Physics in Lean holds 29 libraries: 14 before the expansion, 6 in Wave 1, 7 in Wave 2 Group 1, and 2 in Wave 2 Group 2. The chart title line states that count.

Field level placement applies to panel one and to the Physlib sets, by Richardson's decision of 2 Dec 2026. Panel one counts a bench task as ours when a landed library states the bench task or a recorded schema form of that bench task's class, with the field level placements named in that decision. Panel two counts a Commons problem as ours only when a landed library states that problem. A recorded schema form of that same problem counts. A partial form does not count.

![Coverage chart: Physics in Lean, Physlib, and the gap](docs/coverage-chart.svg)

Full chart file: [docs/coverage-chart.svg](docs/coverage-chart.svg). The gap list, with one proposed library per gap, sits in the expansion audit. Wave 1 of that expansion went live 2 Dec 2026 with six libraries: lean-gauge-vortices, lean-einstein-vlasov, lean-kerr-uniqueness, lean-penrose-inequality, lean-fluid-regularity, and lean-cosmic-censorship. The bench task lean-abelian-higgs-vortices sits in the Physics in Lean set because lean-gauge-vortices landed 2 Dec 2026 stating that bench task. The other five libraries state Commons problem classes, so no other bench count moved in Wave 1. Three problems first placed in the Physics in Lean set (couette-global-stability, wall-transport-branching, and henon-heiles-chaos) were moved to the Neither set on review: the audit lists each as missing.

Wave 2 Group 1, the quantum group, went live 2 Dec 2026 with seven libraries: lean-quantum-information, lean-quantum-error-correction, lean-bell-nonlocality, lean-linear-optics, lean-quantum-foundations, lean-quantum-dynamics, and lean-stochastic-thermodynamics. Two bench tasks moved to the Physics in Lean set in this group: lean-adiabatic-theorem and lean-tur-steady-state. Each sits there because the landed library of the same unit states a recorded schema form of that bench task's class. lean-qi-fidelity-v2 does not sit in that set: lean-quantum-information states the Uhlmann fidelity class, a warm-up class for the recovery task, and it states no recovery statement. The group states no Commons problem by id, so no Commons count moved from this group. Panel two counts a field as Physlib when Physlib holds a library start for that field. The mathematical physics field counts as neither: the Physlib Mathematics folder holds tools for Physlib itself and states no Commons problem class in that field.

Wave 2 Group 2, the packing group, went live 2 Dec 2026 with two libraries: lean-packing-optimization and lean-sphere-geometry-optimization. Five bench tasks moved to the Physics in Lean set in this group: kissing-numbers and tetrahedra-packing, whose classes lean-packing-optimization states, and tammes-spherical-codes, thomson-large-n, and thomson-optimality, whose classes lean-sphere-geometry-optimization states as recorded schema forms, with optimality open. Two bench tasks stay in the Neither set: kelvin-foam and lj-morse-clusters. Each library names them in its gap file as not stated. The group states no Commons problem by id, so no Commons count moved from this group.

Round 2 review, 2 Dec 2026: eight Commons ids left the Physics in Lean set. PC-000017: the problem is the AdS exterior problem, and the library states the flat Schwarzschild statement. PC-000019: the problem needs the positive Lambda classification, and the library does not state it. PC-000023: the library bounds a recorded horizon area, not the least area of the data problem. PC-000025: the problem asks the one-half isotropic bound, and the library states the 8/9 Buchdahl bound. PC-000026: the problem asks nonspherical axisymmetric equilibria, and no declaration states it. PC-000713: the problem asks smoothness, and the library states the Leray energy inequality. PC-000717: the problem is the Onsager endpoint for Euler, and the library states Serrin for Navier-Stokes. PC-000726: the problem asks the steady finite dissipation form, and the library states an ancient bounded energy form. The five gravitation ids fall to Neither. The three fluid dynamics ids fall to Physlib, because Physlib holds a library start for that field. Panel two counts are now 3, 352, and 323.

A full recount on 2 Dec 2026 read every Lean file of all 20 libraries and grepped Physlib in full, at problem level: a problem sits in a set only when a library states that problem or proves theorems on that exact system. That recount stands as evidence for the 20 libraries it read, at problem level. The chart counts at field level, by the decision named above, so its counts differ from the recount counts. maxwell-equilibria sits in the Physics in Lean set at field level, by Richardson's decision of 2 Dec 2026. lean-electromagnetism holds the Maxwell field. That placement is at field level only. It is not a statement level match. The 22 Physlib problems each have a Physlib library start for their bench domain. Eleven of them have no Physlib file on the problem itself: fermion-encoding-lattice-v2, hubbard-encoding-cost, physics-algebra-tensor-rank, quantum-backflow-bound-v2, gluon-amplitude-slp, lattice-yang-mills-bootstrap, rydberg-robust-cz, three-body-periodic-orbits, three-body-periodic-orbits-v2, central-configurations-n8, and site-percolation-square. Eleven more sit in the Physlib set at field level with no Physlib file on the problem itself: ten quantum information domain tasks of mixed kinds (AME states, two BB84 capacity tasks, magic distillation, code distance, two stabilizer rank tasks, holographic entropy rays, the holographic entropy cone, and a CTL task) plus be-triplet-polarizability. Covers never means solved.

## How to contribute

Pick a gap from a gap file. Build it in Lean. Show exit 0 with no sorry. Open a pull request. No claim ships without Lean checking it first. To propose a collaboration, open an issue in this repo.

## References

- Dafermos, Rodnianski, and Shlapentokh-Rothman. Ann. Math. 183 (2016) 787-913. arXiv:1402.7034.
- Dafermos, Holzegel, and Rodnianski, 2016.
- Giorgi, Klainerman, and Szeftel, 2022.
- Jaffe and Witten. Quantum Yang-Mills Theory. Clay problem statement, 2000.
- Feldman and Osterwalder. Ann. Physics 97 (1976) 80-135.
- Full detail sits in each library gap file.

## Citing the project

To cite the program, use:

```bibtex
@misc{physics-in-lean,
  author = {Dackam, Richardson and the Physics in Lean community},
  title = {Physics in Lean: The Lean Physics Libraries},
  year = {2026},
  publisher = {GitHub},
  journal = {GitHub repository},
  howpublished = {\url{https://github.com/richardsondx/physics-in-lean}},
}
```

Cite the hub for the program. Cite one library repo for one library. The BibTeX blocks for each library sit in CITING-BLOCKS.md in this repo.

## Author

Richardson Dackam, independent researcher, Toronto, Canada.
LinkedIn: https://linkedin.com/in/richardsondx
X: https://x.com/RichardsonDx

## License

MIT. See LICENSE.
