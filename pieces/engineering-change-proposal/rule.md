# Engineering Change Proposals

## Applicability

Use an Engineering Change Proposal (ECP) when a change needs an explicit
decision about semantic or authority boundaries: target or non-goals, state or
protocol ownership, cross-component handoff, failure or cleanup, public
behavior, compatibility or ABI, durable shared rules, high-risk probes, unsafe
intermediate states, or multiple independent cutovers.

Do not require an ECP based only on line count, file count, elapsed time, number
of commits, or the usefulness of an ordinary implementation plan. Locally
determined work should remain a patch or use the target project's lighter
record when a small decision deserves provenance.

This file is a source fragment for project-level agent instructions; keeping it
in this library does not make it active.

## Proposal, Not Plan

An ECP is the authoritative proposal for a consequential change, not a frozen
implementation recipe. It should make the following recoverable when relevant:

- the current baseline and the authority that establishes it;
- target and explicit non-goals;
- state and protocol owners, participants, and handoff points;
- failure, cancellation, rollback or fail-forward, and final cleanup;
- protected public interfaces, visible semantics, compatibility, ABI, and
  durable constraints;
- acceptance, validation claims, and genuine stop conditions;
- the decision needed if implementation evidence challenges the target.

Keep internal types, helper APIs, algorithms, file layout, and ordinary commit
order as implementation preferences unless correctness or an external contract
truly depends on them. Resolve implementation detail from live code as late as
practical. Do not use a per-file write set as the default authorization model.

## Implementation Authority

Acceptance of an ECP authorizes only the stated target and protected boundary;
it does not authorize unrelated cleanup or a broader product change. A task or
stage explicitly authorized by the user does not imply authorization for later
stages.

The implementer may change implementation preferences and route details while
preserving the accepted target. Stop before a completion claim or semantic
cutover when evidence requires changing target, non-goals, state or protocol
owner, handoff, failure, cleanup, public behavior, compatibility, ABI, durable
constraints, acceptance, or validation strength.

Engineering cost may justify proposing a reduced target, but the implementer or
agent cannot approve its own reduction. Report the evidence, affected promises,
completed work and its disposition, viable alternatives, and validation impact
to the authority that accepted the target. Never disguise unsupported behavior,
weakened validation, or a narrower implementation as completion.

## Effective State and Closure

A drafted or accepted ECP describes proposed behavior. It does not change
current documentation or contracts merely by being accepted. Update current
truth only when the relevant implementation, validation, and cutover are
complete.

Partially completed work may cut over only if it forms an explicitly accepted,
safe, honest, and independently useful target. Otherwise keep it unreachable,
remove it, or record it as not cut over according to the target project's
normal source-control practice.

After closure, use current code, tests, effective contracts, and live issue
records as authority. Preserve the ECP as decision provenance rather than
rewriting it into a current specification or continuing its execution history.
