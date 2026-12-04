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
| [lean-atomic-molecular](https://github.com/richardsondx/lean-atomic-molecular) | Atomic and molecular physics: recorded hydrogen level algebra, Rydberg wavenumbers, molecular binding class | Tier 1 pilot done, 2 Dec 2026. 9 theorems, 3 statements. States the bench task be-triplet-polarizability class. |
| [lean-quantum-chemistry](https://github.com/richardsondx/lean-quantum-chemistry) | Quantum chemistry: Hueckel algebra for benzene, ethylene and cyclobutadiene totals | Tier 1 pilot done, 2 Dec 2026. 9 theorems, 3 statements. States the bench task benzene-sci-variational class. |
| [lean-coulomb-systems](https://github.com/richardsondx/lean-coulomb-systems) | Coulomb systems: recorded Coulomb pair algebra, jellium neutrality, one Lieb-Oxford shape bound step | Tier 1 pilot done, 2 Dec 2026. 7 theorems, 3 statements. States the Lieb-Thirring and Lieb-Oxford classes. |
| [lean-quantum-magnetism](https://github.com/richardsondx/lean-quantum-magnetism) | Quantum magnetism: recorded Heisenberg dimer algebra, singlet and triplet energies, dimer gap | Tier 1 pilot done, 2 Dec 2026. 9 theorems, 3 statements. States the triangular, kagome, pyrochlore, and J1-J2 ground state classes. |
| [lean-many-body-rigorous](https://github.com/richardsondx/lean-many-body-rigorous) | Rigorous many-body physics: recorded finite spectrum and ground energy, area law bound algebra | Tier 1 pilot done, 2 Dec 2026. 7 theorems, 4 statements. States the Hubbard ground state class, PC-000442 and PC-000601. |
| [lean-random-operators](https://github.com/richardsondx/lean-random-operators) | Random operators: recorded Anderson dimer spectral algebra, centre, radius, eigenvalues | Tier 1 pilot done, 2 Dec 2026. 7 theorems, 3 statements. States the Anderson localization class, PC-000572. |
| [lean-statistical-physics](https://github.com/richardsondx/lean-statistical-physics) | Statistical physics: recorded percolation weights, spin glass overlap, walk subadditivity, Ising pair energy | Tier 1 pilot done, 2 Dec 2026. 9 theorems, 4 statements. States the percolation threshold class, PC-000639, and the bench task site-percolation-square class. |
| [lean-kinetic-theory](https://github.com/richardsondx/lean-kinetic-theory) | Kinetic theory: recorded collision invariant algebra, Maxwellian facts, mean free path, H-theorem sign fact | Tier 1 pilot done, 2 Dec 2026. 8 theorems, 4 statements. States the Boltzmann-Grad, Landau, and Huang-Yang classes. |
| [lean-plasma-mhd](https://github.com/richardsondx/lean-plasma-mhd) | Plasma physics and magnetohydrodynamics: recorded helicity algebra, Taylor state energy identity, Alfven speed, plasma beta | Tier 1 pilot done, 2 Dec 2026. 10 theorems, 3 statements. States TaylorHelicityStatement, MHDEquilibriumStatement, and DynamoOnsetStatement. |
| [lean-nuclear-physics](https://github.com/richardsondx/lean-nuclear-physics) | Nuclear physics: recorded semi-empirical mass formula algebra, mass defect, binding per nucleon, fission gain | Tier 1 pilot done, 2 Dec 2026. 9 theorems, 3 statements. States NuclearStructureStatement, DripLineStatement, and DoubleBetaStatement, PC-000157. |
| [lean-astrophysics](https://github.com/richardsondx/lean-astrophysics) | Astrophysics: recorded central pressure scale, hydrostatic gradient, Chandrasekhar mass, luminosity, escape speed | Tier 1 pilot done, 2 Dec 2026. 11 theorems, 3 statements. States StellarStructureStatement, MaxNeutronStarMassStatement, PC-000074, and NucleosynthesisStatement, PC-000208. |
| [lean-soft-matter](https://github.com/richardsondx/lean-soft-matter) | Soft matter: recorded packing fraction, isostatic contact number, ideal chain size, shear modulus near jamming, diffusion | Tier 1 pilot done, 2 Dec 2026. 11 theorems, 3 statements. States JammingStatement, PC-000531, GlassTransitionStatement, PC-000550, and PolymerDynamicsStatement. |
| [lean-materials](https://github.com/richardsondx/lean-materials) | Materials physics: recorded band gap, photonic midgap frequency, Hall-Petch strength, Arrhenius factor | Tier 1 pilot done, 2 Dec 2026. 9 theorems, 3 statements. States PhotonicBandGapStatement, SuperconductivityStatement, PC-000498, and PhaseStabilityStatement. |
| [lean-biophysics](https://github.com/richardsondx/lean-biophysics) | Biophysics: recorded Michaelis-Menten rate, motor speed and efficiency, folding factor, metabolic rate | Tier 1 pilot done, 2 Dec 2026. 10 theorems, 3 statements. States ProteinFoldingStatement, PC-000784, MolecularMotorStatement, and MetabolicScalingStatement, PC-000794. |
| [lean-geophysics-climate](https://github.com/richardsondx/lean-geophysics-climate) | Geophysics and climate: recorded dipole field, Rayleigh number, climate response, geothermal gradient, reversal rate | Tier 1 pilot done, 2 Dec 2026. 10 theorems, 3 statements. States GeodynamoStatement, PC-000810, ClimateSensitivityStatement, PC-000814, and MantlePlumeStatement, PC-000824. |
| [lean-nonlinear-dynamics](https://github.com/richardsondx/lean-nonlinear-dynamics) | Nonlinear dynamics: recorded Kuramoto order parameter, mean-field coupling, locking margin, billiard orbit length, KAM bound | Tier 1 pilot done, 2 Dec 2026. 11 theorems, 3 statements. States KAMStatement, PC-000702, KuramotoStatement, and BilliardStatement, PC-000688. |
| [lean-celestial-mechanics](https://github.com/richardsondx/lean-celestial-mechanics) | Celestial mechanics: recorded moment of inertia, central configuration multiplier, Lagrange inertia, Lagrange-Jacobi rate | Tier 1 pilot done, 2 Dec 2026. 10 theorems, 4 statements. States ThreeBodyOrbitStatement, ChoreographyStabilityStatement, CentralConfigurationStatement, and SaariStatement, PC-000680. |
| [lean-turbulence](https://github.com/richardsondx/lean-turbulence) | Turbulence: recorded cascade flux, energy spectrum, Kolmogorov scale value, Reynolds number, flatness factor | Tier 1 pilot done, 2 Dec 2026. 10 theorems, 4 statements. States EnergyCascadeStatement, PC-000744, IntermittencyStatement, PC-000715, CouetteStabilityStatement, and WallTransportStatement. |
| [lean-qcd-hadrons](https://github.com/richardsondx/lean-qcd-hadrons) | Quantum chromodynamics and hadrons: recorded plaquette action, Wilson loop area exponent, hadron pair count, string tension | Tier 1 pilot done, 2 Dec 2026. 10 theorems, 4 statements. States LatticeBootstrapStatement, the bench task lattice-yang-mills-bootstrap, GluonAmplitudeStatement, the bench task gluon-amplitude-slp, HadronSpectrumStatement, PC-000166, and StrongCPStatement, PC-000144. |
| [lean-conformal-field-theory](https://github.com/richardsondx/lean-conformal-field-theory) | Conformal field theory: recorded minimal model central charge, Kac weight numerator, Virasoro coefficient, central term | Tier 1 pilot done, 2 Dec 2026. 9 theorems, 4 statements. States VirasoroStatement, MinimalModelStatement, ModularBootstrapStatement, and ConformalWindowStatement, PC-000183. |
| [lean-optics-photonics](https://github.com/richardsondx/lean-optics-photonics) | Optics and photonics, the depth layer: recorded Kerr index shift, second harmonic intensity, photonic gap midgap, band edge ratio | Tier 1 pilot done, 2 Dec 2026. 10 theorems, 4 statements. States PhotonicGapStatement, PC-000380, TopologicalPhotonicsStatement, PC-000407, NonlinearOpticsStatement, and StrongFieldStatement. |
| [lean-quantum-gravity](https://github.com/richardsondx/lean-quantum-gravity) | Quantum gravity and holography: recorded entropy bound, horizon area scale, entropy density, Page fraction | Tier 1 pilot done, 2 Dec 2026. 10 theorems, 4 statements. States HolographicEntropyStatement, PC-000038, HolographicEntropyConeStatement, the bench task hec-7party, EntropyRayStatement, the bench task rep-p3-holographic-6party-v2, and BlackHoleInformationStatement, PC-000005. |
| [lean-foam-cluster-optimization](https://github.com/richardsondx/lean-foam-cluster-optimization) | Foam cluster optimization and the Kelvin foam problem | Tier 1 pilot done, 2 Dec 2026. 11 theorems, 2 statements. |
| [lean-jammed-packings](https://github.com/richardsondx/lean-jammed-packings) | Jammed packings | Tier 1 pilot done, 2 Dec 2026. 11 theorems, 1 statement. |
| [lean-kuramoto-networks](https://github.com/richardsondx/lean-kuramoto-networks) | Kuramoto networks | Tier 1 pilot done, 2 Dec 2026. 10 theorems, 1 statement. |
| [lean-bernasconi-model](https://github.com/richardsondx/lean-bernasconi-model) | The Bernasconi model | Tier 1 pilot done, 2 Dec 2026. 10 theorems, 1 statement. |
| [lean-permanental-dominance](https://github.com/richardsondx/lean-permanental-dominance) | Permanental dominance | Tier 1 pilot done, 2 Dec 2026. 10 theorems, 1 statement. |
| [lean-henon-heiles](https://github.com/richardsondx/lean-henon-heiles) | Henon-Heiles chaos | Tier 1 pilot done, 2 Dec 2026. 11 theorems, 1 statement. |
| [lean-spectral-shape-optimization](https://github.com/richardsondx/lean-spectral-shape-optimization) | Spectral shape optimization and Dirichlet eigenvalue shapes | Tier 1 pilot done, 2 Dec 2026. 11 theorems, 1 statement. |
| [lean-stellarator-coils](https://github.com/richardsondx/lean-stellarator-coils) | Stellarator coils | Tier 1 pilot done, 2 Dec 2026. 10 theorems, 1 statement. |
| [lean-elastic-stars](https://github.com/richardsondx/lean-elastic-stars) | Elastic stars | Tier 1 pilot done, 2 Dec 2026. 9 theorems, 1 statement. |
| [lean-quantum-recovery](https://github.com/richardsondx/lean-quantum-recovery) | Quantum recovery and the fidelity task | Tier 1 pilot done, 2 Dec 2026. 10 theorems, 1 statement. |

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

- Ten Wave 3 expansion repos went live 2 Dec 2026: lean-foam-cluster-optimization, lean-jammed-packings, lean-kuramoto-networks, lean-bernasconi-model, lean-permanental-dominance, lean-henon-heiles, lean-spectral-shape-optimization, lean-stellarator-coils, lean-elastic-stars, and lean-quantum-recovery. Each is a Tier 1 pilot. Each states OpenRSI bench tasks or recorded schema forms of their classes in Lean and proves its first recorded consequences. Counts: 11, 11, 10, 10, 10, 11, 11, 10, 9, and 10 theorems, with 2 statements in lean-foam-cluster-optimization and 1 statement in each of the other nine. Each passed a Mac build check with no sorry and standard axioms only. Physics in Lean now holds 61 libraries. Wave 3 is complete with these repos: the Neither set is empty.
- Four Wave 2 Group 6 expansion repos (the theory group) went live 2 Dec 2026: lean-qcd-hadrons, lean-conformal-field-theory, lean-optics-photonics, lean-quantum-gravity. Each is a Tier 1 pilot. Each states OpenRSI problem classes in Lean and proves its first recorded consequences. Counts: 10, 9, 10, and 10 theorems, with 4 statements each. Each passed an independent checker pass. Physics in Lean now holds 51 libraries. Wave 2 is complete with this group: all 31 Wave 2 libraries landed, 37 expansion libraries with Wave 1. The four new repos hold no .github/workflows/lean.yml file yet. The stored token holds no workflows permission, so the workflow files built in staging are not on those repos yet. Their badges point at a workflow that is not on those repos yet.
- Three Wave 2 Group 5 expansion repos (the dynamics group) went live 2 Dec 2026: lean-nonlinear-dynamics, lean-celestial-mechanics, lean-turbulence. Each is a Tier 1 pilot. Each states OpenRSI problem classes in Lean and proves its first recorded consequences. Counts: 11, 10, and 10 theorems, with 3, 4, and 4 statements. Each passed an independent checker pass. Physics in Lean now holds 47 libraries. The three new repos hold no .github/workflows/lean.yml file yet. The stored token holds no workflows permission, so the workflow files built in staging are not on those repos yet. Their badges point at a workflow that is not on those repos yet.
- Seven Wave 2 Group 4 expansion repos (the field group) went live 2 Dec 2026: lean-plasma-mhd, lean-nuclear-physics, lean-astrophysics, lean-soft-matter, lean-materials, lean-biophysics, lean-geophysics-climate. Each is a Tier 1 pilot. Each states OpenRSI problem classes in Lean and proves its first recorded consequences. Counts: 10, 9, 11, 11, 9, 10, and 10 theorems, with 3 statements each. Each passed an independent checker pass. Physics in Lean now holds 44 libraries. The seven new repos hold no .github/workflows/lean.yml file yet. The stored token holds no workflows permission, so the workflow files built in staging are not on those repos yet. Their badges point at a workflow that is not on those repos yet.
- Eight Wave 2 Group 3 expansion repos (the matter group) went live 2 Dec 2026: lean-atomic-molecular, lean-quantum-chemistry, lean-coulomb-systems, lean-quantum-magnetism, lean-many-body-rigorous, lean-random-operators, lean-statistical-physics, lean-kinetic-theory. Each is a Tier 1 pilot. Each states OpenRSI problem classes in Lean and proves its first recorded consequences. Counts: 9, 9, 7, 9, 7, 7, 9, and 8 theorems, with 3, 3, 3, 3, 4, 3, 4, and 4 statements. Each passed an independent checker pass. Physics in Lean now holds 37 libraries. The eight new repos hold no .github/workflows/lean.yml file yet. The stored token holds no workflows permission, so the workflow files built in staging are not on those repos yet. Their badges point at a workflow that is not on those repos yet.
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

The chart below sorts the 50 bench problems into three sets.

Panel one sorts the 50 OpenRSI-Physics bench problems.

- Physics in Lean covers: 37 problems (maxwell-equilibria, lean-abelian-higgs-vortices, lean-adiabatic-theorem, lean-tur-steady-state, kissing-numbers, tetrahedra-packing, tammes-spherical-codes, thomson-large-n, thomson-optimality, be-triplet-polarizability, site-percolation-square, benzene-sci-variational, lieb-oxford-finite-n, triangular-heisenberg-mps, heisenberg-pyrochlore-lb, lean-taylor-helicity, spherical-dynamo-onset, three-body-periodic-orbits, three-body-periodic-orbits-v2, central-configurations-n8, couette-global-stability, wall-transport-branching, lattice-yang-mills-bootstrap, gluon-amplitude-slp, hec-7party, rep-p3-holographic-6party-v2, kelvin-foam, lj-morse-clusters, jammed-packing-lowdensity, kuramoto-dense-graphs, labs-bernasconi, lieb-permanental-dominance, dirichlet-eigenvalue-shapes, henon-heiles-chaos, elastic-star-compactness, stellarator-coil-reconstruction, and lean-qi-fidelity-v2).
- Physlib covers: 13 problems.
- Neither covers: 0 problems. Wave 3 closed that set on 2 Dec 2026.

Field level placement applies to panel one and to the Physlib sets, by Richardson's decision of 2 Dec 2026. Panel one counts a bench task as ours when a landed library states the bench task or a recorded schema form of that bench task's class, with the field level placements named in that decision.

![Coverage chart: Physics in Lean, Physlib, and the gap](docs/coverage-chart.svg)

## Theorems and lemmas: us, Physlib, and the gap

The chart below counts theorems and lemmas in the Lean files, with the same rule on both sides: a theorem or a lemma at the start of a line.

- Physics in Lean: 1,594 counted results, 1,549 theorems and 45 lemmas, in 61 libraries, counted 4 Dec 2026. All 45 lemmas sit in the floor library.
- Physlib main: 9,961 counted results, 454 theorems and 9,507 lemmas, counted 2 Dec 2026. Physlib states most results as lemmas.
- The gap: 301 of the 678 OpenRSI-Physics Commons problems sit in neither library. No library has started these.

![Theorem and lemma chart: Physics in Lean, Physlib, and the gap](docs/theorem-lemma-chart.svg)

Full chart file: [docs/theorem-lemma-chart.svg](docs/theorem-lemma-chart.svg).

Full chart file: [docs/coverage-chart.svg](docs/coverage-chart.svg). The gap list, with one proposed library per gap, sits in the expansion audit. Wave 1 of that expansion went live 2 Dec 2026 with six libraries: lean-gauge-vortices, lean-einstein-vlasov, lean-kerr-uniqueness, lean-penrose-inequality, lean-fluid-regularity, and lean-cosmic-censorship. The bench task lean-abelian-higgs-vortices sits in the Physics in Lean set because lean-gauge-vortices landed 2 Dec 2026 stating that bench task. The other five libraries state problem classes outside the bench set, so no other bench count moved in Wave 1. Three problems first placed in the Physics in Lean set (couette-global-stability, wall-transport-branching, and henon-heiles-chaos) were moved to the Neither set on review: the audit lists each as missing.

Wave 2 Group 1, the quantum group, went live 2 Dec 2026 with seven libraries: lean-quantum-information, lean-quantum-error-correction, lean-bell-nonlocality, lean-linear-optics, lean-quantum-foundations, lean-quantum-dynamics, and lean-stochastic-thermodynamics. Two bench tasks moved to the Physics in Lean set in this group: lean-adiabatic-theorem and lean-tur-steady-state. Each sits there because the landed library of the same unit states a recorded schema form of that bench task's class. lean-qi-fidelity-v2 does not sit in that set: lean-quantum-information states the Uhlmann fidelity class, a warm-up class for the recovery task, and it states no recovery statement.

Wave 2 Group 2, the packing group, went live 2 Dec 2026 with two libraries: lean-packing-optimization and lean-sphere-geometry-optimization. Five bench tasks moved to the Physics in Lean set in this group: kissing-numbers and tetrahedra-packing, whose classes lean-packing-optimization states, and tammes-spherical-codes, thomson-large-n, and thomson-optimality, whose classes lean-sphere-geometry-optimization states as recorded schema forms, with optimality open. Two bench tasks stay in the Neither set: kelvin-foam and lj-morse-clusters. Each library names them in its gap file as not stated.

Wave 2 Group 3, the matter group, went live 2 Dec 2026 with eight libraries: lean-atomic-molecular, lean-quantum-chemistry, lean-coulomb-systems, lean-quantum-magnetism, lean-many-body-rigorous, lean-random-operators, lean-statistical-physics, and lean-kinetic-theory. Six bench tasks moved to the Physics in Lean set in this group: be-triplet-polarizability, whose class lean-atomic-molecular states as a recorded schema form, and site-percolation-square, whose class lean-statistical-physics states, both from the Physlib set; and benzene-sci-variational, whose class lean-quantum-chemistry states, lieb-oxford-finite-n, whose class lean-coulomb-systems states, and triangular-heisenberg-mps and heisenberg-pyrochlore-lb, whose classes lean-quantum-magnetism states, all from the Neither set. frontier-lieb-thirring-3d did not move: its set in the bench data is frontier, not full, so it sits outside the 50 bench problems of panel one. lean-coulomb-systems states the Lieb-Thirring class in general form.
Wave 2 Group 4, the field group, went live 2 Dec 2026 with seven libraries: lean-plasma-mhd, lean-nuclear-physics, lean-astrophysics, lean-soft-matter, lean-materials, lean-biophysics, and lean-geophysics-climate. Two bench tasks moved to the Physics in Lean set in this group: lean-taylor-helicity, which lean-plasma-mhd states as TaylorHelicityStatement, that bench task; and spherical-dynamo-onset, which lean-plasma-mhd states as DynamoOnsetStatement, a recorded schema form of that bench task's class. Both moved from the Neither set. stellarator-coil-reconstruction did not move: lean-plasma-mhd names it in GAP G5 as not built.

Wave 2 Group 5, the dynamics group, went live 2 Dec 2026 with three libraries: lean-nonlinear-dynamics, lean-celestial-mechanics, and lean-turbulence. Five bench tasks moved to the Physics in Lean set in this group: three-body-periodic-orbits, three-body-periodic-orbits-v2, and central-configurations-n8, whose classes lean-celestial-mechanics states as recorded schema forms, all from the Physlib set; and couette-global-stability and wall-transport-branching, whose classes lean-turbulence states as recorded schema forms, both from the Neither set. henon-heiles-chaos did not move: lean-nonlinear-dynamics names it in GAP G7 as not built.

Wave 2 Group 6, the theory group, went live 2 Dec 2026 with four libraries: lean-qcd-hadrons, lean-conformal-field-theory, lean-optics-photonics, and lean-quantum-gravity. Four bench tasks moved to the Physics in Lean set in this group: lattice-yang-mills-bootstrap and gluon-amplitude-slp, whose classes lean-qcd-hadrons states as recorded schema forms, and hec-7party and rep-p3-holographic-6party-v2, whose classes lean-quantum-gravity states as recorded schema forms, all from the Physlib set. physics-algebra-tensor-rank did not move: lean-conformal-field-theory names it in GAP G5 as not built. rydberg-robust-cz did not move: lean-optics-photonics states no Rydberg class. Wave 2 is complete with this group.

Wave 3 Group 1, the packing group, went live 2 Dec 2026 with one library: lean-foam-cluster-optimization. Two bench tasks moved to the Physics in Lean set in this group: kelvin-foam, which lean-foam-cluster-optimization states as KelvinFoamStatement, that bench task; and lj-morse-clusters, which it states as ClusterMinEnergyStatement, a recorded schema form of that bench task's class. Both moved from the Neither set.

Wave 3 Group 2, the condensed matter group, went live 2 Dec 2026 with four libraries: lean-jammed-packings, lean-kuramoto-networks, lean-bernasconi-model, and lean-permanental-dominance. Four bench tasks moved to the Physics in Lean set in this group: jammed-packing-lowdensity, which lean-jammed-packings states as JammedPackingStatement; kuramoto-dense-graphs, which lean-kuramoto-networks states as KuramotoResistanceStatement; labs-bernasconi, which lean-bernasconi-model states as BernasconiStatement; and lieb-permanental-dominance, which lean-permanental-dominance states as PermanentalDominanceStatement, each a recorded schema form of that bench task's class. All four moved from the Neither set.

Wave 3 Group 3, the dynamics group, went live 2 Dec 2026 with two libraries: lean-henon-heiles and lean-spectral-shape-optimization. Two bench tasks moved to the Physics in Lean set in this group: henon-heiles-chaos, which lean-henon-heiles states as HenonHeilesChaosStatement; and dirichlet-eigenvalue-shapes, which lean-spectral-shape-optimization states as DirichletShapeStatement, each a recorded schema form of that bench task's class. Both moved from the Neither set.

Wave 3 Group 4, the fluids and gravitation group, went live 2 Dec 2026 with two libraries: lean-stellarator-coils and lean-elastic-stars. Two bench tasks moved to the Physics in Lean set in this group: stellarator-coil-reconstruction, which lean-stellarator-coils states as StellaratorCoilStatement; and elastic-star-compactness, which lean-elastic-stars states as ElasticStarStatement, each a recorded schema form of that bench task's class. Both moved from the Neither set.

Wave 3 Group 5, the formal proofs group, went live 2 Dec 2026 with one library: lean-quantum-recovery. One bench task moved to the Physics in Lean set in this group: lean-qi-fidelity-v2, which lean-quantum-recovery states as UniversalRecoveryStatement, a recorded schema form of that bench task's class. It moved from the Neither set. Wave 3 is complete with this group: the Neither set is empty.

A full recount on 2 Dec 2026 read every Lean file of all 20 libraries and grepped Physlib in full, at problem level: a problem sits in a set only when a library states that problem or proves theorems on that exact system. That recount stands as evidence for the 20 libraries it read, at problem level. The chart counts at field level, by the decision named above, so its counts differ from the recount counts. maxwell-equilibria sits in the Physics in Lean set at field level, by Richardson's decision of 2 Dec 2026. lean-electromagnetism holds the Maxwell field. That placement is at field level only. It is not a statement level match. The 13 Physlib problems each have a Physlib library start for their bench domain. Five of them have no Physlib file on the problem itself: fermion-encoding-lattice-v2, hubbard-encoding-cost, physics-algebra-tensor-rank, quantum-backflow-bound-v2, and rydberg-robust-cz. Eight more sit in the Physlib set at field level with no Physlib file on the problem itself: eight quantum information domain tasks of mixed kinds (AME states, two BB84 capacity tasks, magic distillation, code distance, two stabilizer rank tasks, and a CTL task). Covers never means solved.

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

Cite the hub for the program. Cite one library repo for one library.

## Author

Richardson Dackam, independent researcher, Toronto, Canada.
LinkedIn: https://linkedin.com/in/richardsondx
X: https://x.com/RichardsonDx

## License

MIT. See LICENSE.
