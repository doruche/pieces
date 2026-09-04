---
name: engineering-change-proposal
description: Classify, draft, review, execute, revise, or close an Engineering Change Proposal for consequential changes to targets, ownership, cross-component protocols, public behavior, compatibility, ABI, durable constraints, risky probes, or semantic cutovers. Do not use merely because work is large, spans many files, or needs an ordinary implementation plan.
---

# Engineering Change Proposal

Use the smallest change-control artifact that protects the real semantic and
authority boundaries. Treat an ECP as a proposal and authorization record, not
as a durable prediction of implementation details.

## Classify the Work

Read the target project's instructions, live implementation, tests, current
contracts or equivalent authority, active change material, and current issues.
Use an ECP when the work needs a decision about one or more of:

- target, non-goals, or acceptance;
- state or protocol ownership and cross-component handoff;
- failure, cancellation, rollback or fail-forward, or final cleanup;
- public behavior, compatibility, ABI, or durable shared constraints;
- a high-risk probe, unsafe intermediate state, or multiple independent
  semantic cutovers;
- a possible target renegotiation that the implementer may not approve alone.

Do not promote a locally determined change merely because it is large, takes
multiple commits, or benefits from planning. Follow a lighter project-local
record when only a small decision or reusable investigation needs provenance.

## Establish the Proposal

Follow the target project's existing format. If none exists and an example
would help, read
[references/minimal-shape.md](references/minimal-shape.md) as a non-normative
fallback.

Recover the current baseline from current authority. If the project maintains
effective contracts, link the relevant current rules and describe only the
actual proposed delta. If it does not, use live code, tests, API documentation,
or another reliable baseline; do not create a contract system as a prerequisite
for the ECP.

Resolve the target, non-goals, owners, handoff, failure and cleanup,
public/durable impact, acceptance, and stop conditions far enough for a reviewer
to distinguish implementation freedom from a semantic change. Do not freeze
types, helpers, file lists, algorithms, or exact future commands without a
concrete correctness or authorization reason.

Merely creating an ECP does not authorize implementation. Record acceptance or
authorization according to the target project's governance.

## Review the Boundary

Check that:

- the target is reachable without contradicting its protected boundaries;
- every important mutable fact and transition has one owner;
- cross-component authority handoff and final cleanup are explicit;
- proposed behavior is not written as already effective;
- acceptance evidence matches the externally claimed scope;
- unsupported behavior, limitations, and unrun validation remain visible;
- route details can evolve without reopening the semantic decision;
- genuine target or ownership changes have an explicit stop and decision path.

Do not treat missing future type names, file paths, algorithms, exhaustive
corner cases, or exact commands as defects unless the omission hides an
unresolved semantic boundary.

## Implement and Incorporate Feedback

Resolve the next useful implementation slice from live source and evidence.
Within the accepted boundary, adjust internal structure and route choices
directly. Keep probes narrow: state their hypothesis, protected boundary,
failure signal, evidence write-back, and exit condition, and do not let a
working probe become a permanent abstraction without a separate decision.

Stop before completion or cutover if evidence requires changing target,
non-goals, owners, handoff, failure, cleanup, public behavior, compatibility,
ABI, durable constraints, acceptance, or validation strength.

When engineering cost challenges the target, report:

- concrete cost or failure evidence;
- the completed slice and whether it can safely remain;
- affected guarantees and correctness invariants;
- viable route correction, reduced-target, successor-change, and not-cut-over
  options;
- validation consequences and the decision authority required.

The implementer may propose but must not approve a weaker target. Continue only
after the appropriate authority accepts the new boundary.

## Cut Over and Close

Verify every acceptance claim against actual code, tests, runtime evidence, and
explicitly unrun scope. At cutover, update only the current authority surfaces
that truly changed. If effective contracts exist, update the affected rules and
provenance only now; otherwise update the project's actual current
documentation and tests without creating a second truth source.

If no safe and honest target was accepted and validated, record the work as not
cut over and leave current truth unchanged. After closure, freeze the ECP as
decision provenance. Future related work starts from live sources and receives
its own classification rather than silently reopening the historical proposal.

## Output

State the decision boundary, authorization state, evidence, effective cutover
or not-cut-over result, and any decision still required. Avoid empty sections,
duplicated execution logs, and completion claims based on intent or partial
progress.
