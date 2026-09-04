# Effective Contracts

## Applicability

Adopt this rule when a project maintains durable rules shared across changes,
components, owners, or external interfaces. Do not create contracts for facts
that are local, obvious from code, or unlikely to be reused.

This file is a source fragment for project-level agent instructions; keeping it
in this library does not make it active.

## Current Authority

An effective contract describes rules that are in force now. A proposal,
accepted target, implementation plan, or partially working branch does not
become current truth until the required validation and cutover complete.

Keep one normative home for each shared rule. Historical proposals and change
records may explain its origin, but they must not remain competing current
authorities. Use Git and linked provenance for history instead of preserving
parallel current versions.

Before relying on or changing a contract, read the relevant live code, tests,
current contract, and active change material. If they disagree, treat the
disagreement as an inconsistency to resolve; do not silently choose the source
that makes the task easiest.

## What Belongs in a Contract

Place a constraint at the narrowest durable owner:

- keep function- or type-local invariants in code, assertions, comments, and
  focused tests;
- keep rules needed only by one proposal or migration in that change record;
- promote a rule into an effective contract when multiple components, future
  changes, or an external interface need to rely on it.

Contracts are not repository encyclopedias. Extract the smallest closure needed
by current work: the affected rules, their unique owners, and the direct
dependencies needed to understand their behavior. Do not inventory an entire
domain merely because one rule was touched.

## Contract Content

A contract should make the following recoverable when they matter:

- normative behavior and explicit scope or non-scope;
- the state or protocol owner and what non-owners hold;
- handoff, publication, commit, or linearization points;
- failure, cancellation, rollback or fail-forward, and final cleanup;
- externally visible behavior, compatibility, or ABI boundaries;
- what a violation looks like and how the rule is enforced or validated;
- the effective change or evidence from which the current rule came.

Use stable headings or identifiers only when actual cross-document references
need them. Do not freeze internal types, helper names, file layout, incidental
algorithms, one run's full log, or historical alternatives as normative rules.

Organize contracts by semantic owner and by rules that change and are proved
together, not by mechanically mirroring the source tree. Cross-component work
still needs one protocol owner; “shared ownership” does not resolve duplicated
authority or unowned cleanup.

## Change and Cutover

Proposed changes remain outside the effective contract. When a validated change
cuts over, update the affected current rules and their provenance together. If
the change does not cut over, leave the effective contract unchanged.

Existing behavior that has never been documented may be extracted directly
from live code, tests, and reliable historical evidence. Describe it as an
effective baseline rather than pretending that the extraction newly introduced
the behavior.

Stop and report when the effective rule cannot be stated without conflicting
owners, when the intended cutover is only partial or ambiguous, or when the
available evidence does not prove the claimed scope.
