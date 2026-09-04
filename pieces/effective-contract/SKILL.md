---
name: effective-contract
description: Establish, extract, review, or update the durable rules that are effective across changes, components, owners, or external interfaces. Use when work needs a current contract surface or changes an existing one; do not use for local implementation invariants, proposed behavior before cutover, or general repository documentation.
---

# Effective Contract

Maintain a small, current, evidence-backed normative layer. Preserve the
separation between behavior effective now and behavior merely proposed or under
implementation.

## Establish the Boundary

Read the target project's instructions and existing documentation conventions.
Inspect the relevant live owners, callers, tests, current contracts, active
change material, and validation evidence. Do not infer the effective rule from
a historical proposal alone.

Classify each candidate constraint before creating documentation:

- local to a function or type: keep it in code, comments, assertions, or tests;
- local to a proposal or migration: keep it with that change;
- reused across components, changes, owners, or an external interface: consider
  an effective contract.

If no contract layer exists, introduce only the smallest surface justified by
the current task. Do not bootstrap a repository-wide catalog.

## Recover the Effective Rule

Identify the normative behavior, scope and non-scope, unique state or protocol
owner, participating components, and direct dependencies. For cross-boundary
behavior, recover the handoff or linearization point and the owners of failure,
cancellation, rollback or fail-forward, and final cleanup.

Separate:

- the rule that consumers may rely on;
- the reason for the rule;
- its current implementation locations;
- enforcement or validation evidence;
- provenance.

Do not promote current type names, helpers, file layout, incidental algorithms,
or one validation run into normative constraints unless external behavior or a
real proof obligation depends on them.

## Write or Review the Contract

Follow the target project's established format. If none exists and a concrete
shape would help, read
[references/minimal-shape.md](references/minimal-shape.md) as a non-normative
fallback. Preserve the information obligations, not its headings.

Check that:

- the rule has one current normative home;
- the owner can actually preserve it;
- non-owners hold snapshots, capabilities, tokens, requests, or other clearly
  bounded representations rather than parallel authority;
- failure and cleanup remain owned on every relevant path;
- violation and enforcement are concrete enough to review;
- the document does not claim more than current evidence proves.

Resolve conflicts among contract, code, and tests explicitly. Do not rewrite
the contract to match an accidental implementation or declare the code wrong
solely because a possibly stale document differs.

## Change and Cutover

Keep a proposed delta in the project's change artifact while implementation and
validation are incomplete. If the project uses Engineering Change Proposals,
the ECP owns that target and its authorization; this skill does not require an
ECP when the project uses another legitimate change path.

At cutover, update only the affected effective rules and provenance. If the
change is abandoned, reduced without approval, or not sufficiently validated,
leave the effective contract unchanged and report the unresolved decision.

After cutover, treat the current contract as normative and the change material
as provenance. Do not maintain duplicate consolidated truth in closed proposals.

## Output

Report which rules became current, which existing rules changed, the evidence
supporting that scope, and any proposal that remains not effective. Avoid empty
contract sections, speculative adjacent rules, and placeholder completeness.
