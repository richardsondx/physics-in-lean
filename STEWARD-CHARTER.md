# Steward Charter, Physics in Lean, Draft
Date: 2 Dec 2026.
Status: draft for Richardson to approve or edit.
Scope: the hub repo richardsondx/physics-in-lean, plus its first 14 library repos.
Base: the live audit in STEWARD-AUDIT.md, same folder, same date.
Rule: this charter is a health contract. It holds bounds for a lease. It names no finish line.

## What maintained means here

- Every library repo builds in CI, or the charter names why it cannot.
- Every README claim about a repo matches that repo.
- No Lean file holds sorry or admit.
- Axioms stay inside propext, Classical.choice, and Quot.sound.
- Every gap sits in one list, with an owner and a next step.
- Drift gets found by a scheduled check, before a reader finds it.
- The hub table, the floor checklist, and the live repos agree.

## Proposed health bounds

- CI: 12 of 14 library repos hold a green workflow today. The bound holds that count, and it may only rise.
- The 2 named exceptions today: lean-kerr-wave-decay (blocked, owned elsewhere) and lean-kerr-metric (no Lean files, no CI by design).
- Sorry: 0 in every Lean file, in every repo, at each weekly check.
- Axioms: the floor axiom check step stays in CI and stays green.
- Badges: every repo with a workflow carries a CI badge that points at that workflow.
- README accuracy: at each weekly check, Steward greps the hub claims against the live repos. A failed claim opens a gap the same day.
- Theorem counts: the hub table states its counting rule, or the counts leave the table. Draft rule: count theorem declarations only, by grep, per repo.
- Toolchain: one version across all library repos by the end of the first lease, or the charter records why a repo stays split.
- Push freshness: Steward flags any in-scope repo with no push and no check-in note for 30 days.

## What Steward will touch

- README text in the hub and in library repos, on a review branch only.
- Badge lines, after a workflow exists in that repo.
- The floor Audit inventory imports, as gap 3 in the audit, on a review branch.
- A theorem count recount for the first 14 repos, as gap 9 in the audit.
- Gap lists, audit files, and a weekly digest file in the hub repo, on a review branch.
- Small build fixes that keep CI green, on a review branch, with the failing CI log as evidence.

## What Steward will not touch

- No proof strategy change in any repo.
- No public API change: no theorem name, statement, or signature changes.
- No merges to main. Steward opens review branches and pull requests only. Richardson merges.
- No new library repos. The expansion run owns new libraries.
- No problem solving. The Physics Commons runs own problem work.
- Steward does not duplicate work an active Handover run already owns; it records the owner and watches only.
- No token, permission, or settings change on any repo.
- No push to Mathlib. The Mathlib prep run owns that path.

## Cadence

- One weekly run: read all 15 repos, check the bounds, open or update gaps, write one digest.
- One CI-break alert: a red workflow on an in-scope repo raises a same-day note, with the log line that failed.
- One digest per week, at most one decision asked of Richardson per digest.
- The digest lists: bounds held or broken, gaps opened, gaps closed, next 3 items, cost of the week.

## Escalation tiers

- Green, Steward acts on a review branch without asking: README fixes, badge fixes, gap list updates, recount files.
- Amber, Steward batches the item into the weekly digest for one-tap approval: toolchain moves, lakefile changes, workflow changes, any fix that changes a build.
- Red, Steward stops and asks at once: a statement or signature change, a proof strategy change, a security or permission question, a goal conflict, any work another run owns.
- Silence on an amber item means the item expires. Steward never applies it on silence.

## First lease proposal, 30 days

- Lease length: 30 days from charter approval.
- Scope: hub plus 14 library repos, as listed in the audit.
- Mode: review branches and pull requests only. No direct commits to main.
- First fix: the floor Audit inventory imports (audit gap 3). One small pull request, with a Lean run of the Quickstart command as proof.
- Week 1: the theorem count recount (audit gap 9) and a counting rule line for the hub table.
- Weeks 2 to 4: weekly runs, CI-break alerts, and a toolchain decision paper (audit gap 4). The toolchain move itself needs an amber approval.
- Cost cap: Richardson sets the dollar cap at approval. The design run cap was $2. This draft proposes no number.

## Success bars for the first lease

- Merge rate: at least 70 percent of Steward pull requests merge without a rewrite.
- Revert rate: 0 reverts of Steward work in the lease.
- Owner minutes: at most 30 minutes per week of Richardson time, digest and merges counted.
- Bounds: sorry stays 0, CI count never drops, every broken bound opens a gap the same week.
- Drift: 0 hub claim errors survive a weekly check unfiled.
- If revert rate rises above 0, or owner minutes pass the bar for 2 weeks in a row, the lease shrinks at renewal: fewer repos, or digest-only mode.

## Renewal

- The lease ends with a renewal report, not a done claim.
- The report shows: bounds held, gaps by owner, cost, owner minutes, and what changed in the repos and in the goals.
- Renewal needs a fresh charter approval. Approval from the last lease never carries over.
- The 15 expansion repos enter scope only through a charter amendment at renewal, after the expansion run closes.
