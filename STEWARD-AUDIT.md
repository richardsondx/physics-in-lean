# Steward Audit, Physics in Lean
Date: 2 Dec 2026.
Scope: the hub repo richardsondx/physics-in-lean, plus the 14 library repos in the hub table at audit start.
Method: live reads through the GitHub token route on 2 Dec 2026.
Steward read every repo tree, every README, every toolchain file, and every Lean file.
Steward ran no Lean build in this audit.
A sorry count here means a text grep for sorry or admit in Lean files.
Files ready for a review branch. No commit was made.

## Live baseline, per repo

| Repo | CI | README badge | Toolchain | Lakefile | Lean files | Sorry / admit | Last pushed (UTC) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| physics-in-lean (hub) | No, by design | License only | None | No | 0 | 0 | 2026-12-02 12:22 |
| lean-geometry-pde | Yes | CI, Lean, License, Mathlib review | v4.36.0, in lean-phase1 | lakefile.toml, in lean-phase1 | 37 | 0 | 2026-12-02 07:19 |
| lean-quantum-mechanics | Yes | CI, Lean, License | v4.23.0 | lakefile.lean | 1 | 0 | 2026-12-01 19:21 |
| lean-kerr-wave-decay | No | None | None | No | 3 | 0 | 2026-11-29 07:35 |
| lean-kerr-metric | No, by design | License only | None | No | 0 | 0 | 2026-12-01 20:04 |
| lean-kerr-stability | Yes | CI, Lean, License | v4.23.0 | lakefile.lean | 1 | 0 | 2026-12-01 20:15 |
| lean-mass-gap | Yes | CI, Lean, License | v4.23.0 | lakefile.lean | 2 | 0 | 2026-12-01 19:23 |
| lean-yang-mills | Yes | CI, Lean, License | v4.36.0 | lakefile.lean | 3 | 0 | 2026-12-01 20:01 |
| lean-classical-mechanics | Yes | CI, Lean, License | v4.23.0 | lakefile.lean | 1 | 0 | 2026-12-01 19:29 |
| lean-thermodynamics-statmech | Yes | CI, Lean, License | v4.23.0 | lakefile.lean | 1 | 0 | 2026-12-01 20:01 |
| lean-fluid-dynamics | Yes | CI, Lean, License | v4.23.0 | lakefile.lean | 1 | 0 | 2026-12-01 20:01 |
| lean-cosmology | Yes | CI, Lean, License | v4.23.0 | lakefile.lean | 1 | 0 | 2026-12-01 20:01 |
| lean-condensed-matter | Yes | CI, Lean, License | v4.23.0 | lakefile.lean | 1 | 0 | 2026-12-01 20:01 |
| lean-standard-model | Yes | CI, Lean, License | v4.23.0 | lakefile.lean | 1 | 0 | 2026-12-01 20:01 |
| lean-electromagnetism | Yes | CI, Lean, License | v4.23.0 | lakefile.lean | 1 | 0 | 2026-12-01 20:01 |

- Lean file count does not count lakefile.lean.
- CI yes means the tree holds .github/workflows/lean.yml.
- The Dec 1 audit found CI in 1 of 14 library repos.
- Live reads today find CI in 12 of 14 library repos.
- The Dec 1 CI fix run pushed the change. See the owned work section.
- Sorry grep found 0 in every Lean file in all 15 repos.
- The floor workflow now holds an axiom check step, added by the Dec 2 consolidation push.

## Hub README claims, checked live

- Claim: the floor sits at 46 of 48 checklist items. Result: pass.
- Evidence: lean-geometry-pde, docs/CHECKLIST.md, header reads Done: 46 of 48.
- Claim: quantum mechanics proves six theorems. Result: pass.
- Evidence: lean-quantum-mechanics, lean/QuantumMechanics.lean, holds 6 theorem declarations.
- Claim: cosmology proves 31 theorems, the standard model proves 66. Result: pass.
- Evidence: a declaration grep gives 31 and 66 in those repos.
- Claim: Physics in Lean now holds 29 libraries. Result: pass for the table count.
- Evidence: the hub README table lists 29 rows. This audit covers the first 14 only.
- Claim: the BibTeX blocks sit in CITING-BLOCKS.md in this repo. Result: fail.
- Evidence: the live hub tree holds LICENSE, README.md, docs/coverage-chart.svg, docs/logo.png. No CITING-BLOCKS.md exists in the repo.
- Claim: this repo holds this README, the license, and the logo. Result: fail, small.
- Evidence: the live tree also holds docs/coverage-chart.svg.
- Claim: the Quickstart Audit command exits 0 with no sorry. Result: not verified, code points the other way.
- Evidence: lean-geometry-pde, Audit/MathlibInventory.lean, line 36, imports Mathlib.Analysis.Distribution.SchwartzSpace.
- The Dec 1 CI fix report records that module as removed from the pinned Mathlib.
- Steward did not run the command. A Lean run must settle this claim.
- Claim set: theorem counts in the library table. Result: mixed, method not stated.
- A grep for theorem and lemma declarations matches the hub count in 3 repos: quantum mechanics 6, cosmology 31, standard model 66.
- The same grep gives higher counts in 6 repos: classical mechanics 36 vs 15, thermodynamics 40 vs 27, fluid dynamics 82 vs 49, condensed matter 78 vs 25 new, electromagnetism 19 vs 9, Kerr wave decay 19 vs 13.
- The hub states no counting rule, so a reader cannot check these numbers.

## Top 10 gaps, ranked

1. OWNED ELSEWHERE: CI and badges for the library repos.
- Owner: the CI fix run in ~/workspace/handover-physics-in-lean-hub-2026-11-28/.
- Status: done. That run pushed CI and badges to 14 of the 15 audited repos on 1 Dec 2026.
- Live reads today confirm the pushes. Steward takes no action here.

2. OWNED ELSEWHERE: lean-kerr-wave-decay has no build setup at all.
- Evidence: lean-kerr-wave-decay tree holds no workflow, no toolchain, no lakefile, and 3 Lean files.
- Owner: the same CI fix run. It holds this repo out on purpose.
- Status: blocked. Its floor files need KerrMetric.lean, and that file failed under v4.36.0 in the Dec 1 record.
- The Dec 2 consolidation push changed the floor Kerr files. No run has re-checked this blocker since.
- Steward watches this item. Steward does not start it.

3. The floor Audit inventory files import a removed Mathlib module.
- Evidence: lean-geometry-pde, Audit/MathlibInventory.lean line 36 and Audit/MathlibInventory-v02.lean line 41.
- Both files import Mathlib.Analysis.Distribution.SchwartzSpace as one module.
- The pinned Mathlib holds that name as a folder of submodules only.
- Impact: the hub Quickstart tells a new reader to run one of these files.
- No active run owns this fix. This is open Steward work, small and safe.

4. Toolchains split across two Lean versions.
- Evidence: 10 library repos pin v4.23.0. Two repos pin v4.36.0: lean-geometry-pde and lean-yang-mills.
- The hub README names Mathlib v4.36.0 as the program baseline.
- The hub README status section calls one shared toolchain a next fix.
- No active run owns this fix. This is open Steward work, and it needs a charter decision first.

5. OWNED ELSEWHERE: CITING-BLOCKS.md is missing from the hub repo.
- Evidence: hub README line 219 names the file. The live hub tree holds no such file.
- Owner: the hub sync check in ~/workspace/handover-physics-in-lean-hub-2026-11-28/.
- Status: that run found this error on 2 Dec 2026. A local CITING-BLOCKS.md sits in that folder, not pushed. The fix waits on a route pick.
- Steward records the owner. Steward does not push the file.

6. OWNED ELSEWHERE: the 15 expansion repos carry badges that point at missing workflows.
- Evidence: the hub README status section states this in plain words for all three waves.
- Owner: ~/workspace/handover-physics-in-lean-expansion-2026-12-02/.
- Status: that run built the workflow files in staging. The stored token holds no Workflows permission, so no push carried them.
- These 15 repos sit outside this audit scope. Steward watches only.

7. OWNED ELSEWHERE: the floor holds 2 open checklist items, RFC approval and the Mathlib merge.
- Evidence: lean-geometry-pde, docs/CHECKLIST.md, 46 of 48 done, 2 unchecked.
- Owner: ~/workspace/handover-geometry-pde-mathlib-prep-2026-12-01/ holds the RFC draft and the merge plan.
- Status: both items need a Mathlib maintainer. No agent run closes them alone.

8. OWNED ELSEWHERE: the Yang-Mills statement files stay out of lean-yang-mills.
- Evidence: the live lean-yang-mills tree holds 3 Lean files, and no statement file.
- Owner: ~/workspace/handover-yang-mills-qft-2026-11-28/.
- Status: its judge found the v05 spec unsatisfiable on 1 Dec 2026. A fix cycle 4 plan waits for a Stage 2 approval.
- Steward takes no action here.

9. Hub theorem counts use no stated counting rule.
- Evidence: the claim check above. Counts match a plain grep in 3 repos and differ in 6 repos.
- Impact: a reader cannot verify the table. A wrong count can sit live for weeks.
- No active run owns a recount of the first 14 repos. This is open Steward work.

10. No standing watch guards drift between manual sync checks.
- Evidence: the hub STATUS record shows drift found on 30 Nov, 1 Dec, and 2 Dec, each time by a manual check.
- The hub folder runs that sync check by hand. No schedule owns it.
- Impact: the CITING-BLOCKS error and the stale floor counts all reached the live README first.
- This is the core Steward job, after Richardson moves the cadence into a lease.

## Already in progress or done elsewhere

- CI and badge rollout, Dec 1: done for 14 of 15 repos. Owner folder: ~/workspace/handover-physics-in-lean-hub-2026-11-28/, files ci-fix-report-2026-12-01.md and the four Mac push resume reports. Live reads confirm the result.
- Hub README sync checks: active practice in the same hub folder. Its 2 Dec check found the 29 library expansion and the CITING-BLOCKS error. Steward must not run a second sync.
- Library expansion, Waves 1 and 2: done today, 15 new repos live. Owner folder: ~/workspace/handover-physics-in-lean-expansion-2026-12-02/. That folder also holds staging for 5 more repos: lean-atomic-molecular, lean-coulomb-systems, lean-many-body-rigorous, lean-quantum-chemistry, lean-quantum-magnetism.
- Missing library analysis: done. Owner folder: ~/workspace/physics-in-lean-openrsi-gap-2026-12-02/, file MISSING-LIBRARIES.md. It lists 38 missing libraries. The expansion run owns the build order from that list.
- Physics Commons problem solving: active today. Owner folders: ~/workspace/handover-physics-commons-solve-2026-12-02/ (Problem 63, no solution found), ~/workspace/handover-physics-commons-bell82-2026-12-02/, ~/workspace/handover-physics-commons-rotor64-2026-12-02/, ~/workspace/handover-physics-commons-thomson28-2026-12-02/. Problem solving is not repo maintenance. Steward does not join it.
- Floor consolidation: done today. Owner folder: ~/workspace/handover-geometry-pde-consolidation-2026-12-02/. It landed the staging tree on lean-geometry-pde main, with the axiom check step in CI.
- Mathlib merge prep: active since Dec 1. Owner folders: ~/workspace/handover-geometry-pde-mathlib-prep-2026-12-01/ and ~/workspace/handover-geometry-pde-readiness-2026-12-01/.
- Floor OS form repair: active since Dec 1. Owner folder: ~/workspace/handover-os-floor-repair-2026-12-01/. It owns the Osterwalder-Schrader form files in the floor.
- Yang-Mills statement fix cycles: active. Owner folder: ~/workspace/handover-yang-mills-qft-2026-11-28/.
- Checked, no overlap with this audit: ~/workspace/handover-lemma-council-2026-12-02/ (Handover method), ~/workspace/handover-provenance-runner-2026-12-02/ (Handover tooling, merged), ~/workspace/handover-lefttosolve-misstated-reopen-2026-12-02/ (a different repo, open-math-agents).

## Drift list, docs vs reality

- Hub README names CITING-BLOCKS.md in the hub repo. The repo holds no such file.
- Hub README says the hub holds the README, the license, and the logo. The tree also holds docs/coverage-chart.svg.
- Hub README Quickstart claims the Audit inventory run exits 0. The file imports a removed module. No live run backs the claim today.
- Hub README theorem counts follow no stated rule. A reader cannot reproduce 6 of the counted rows.
- The Dec 1 CI audit in the hub folder reads as current in its folder. Live state passed it on Dec 1: 12 of 14 library repos now hold CI. Any reader of that audit alone gets a stale picture.
- Hub README says toolchains differ per repo and calls a shared toolchain a next fix. Live state agrees. This line is accurate, and gap 4 tracks it.

## Coverage and limits

- Live read coverage: 15 of 15 repos, trees and files, on 2 Dec 2026.
- Steward ran no Lean build. Build health rests on each repo CI record and on the Dec 1 and Dec 2 run reports.
- This audit covers the hub plus the first 14 libraries only.
- The 15 expansion repos entered the hub table today. A charter amendment must add them before Steward audits them.
- Duplicate check: 6 of the 10 ranked gaps are owned or done elsewhere. Steward claims only gaps 3, 4, 9, and 10 as open work, and gap 10 needs a lease first.
