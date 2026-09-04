# Minimal Engineering Change Proposal Shape

This is a fallback example, not a required template. Follow the target
project's conventions when they exist. Rename, combine, reorder, or omit
sections as long as the proposal preserves the relevant information
obligations. Do not fill unused sections with placeholders.

```markdown
# <Change title>

Decision and effective-state summary: <who has accepted which target, whether
implementation is authorized, and whether any change is pending, cut over, or
not cut over>

## Baseline and problem

<What is true now, how it is known, and why a change is being proposed.>

## Target and non-goals

<The capability or guarantee to establish and nearby behavior deliberately left
out.>

## Ownership and protected boundaries

<State and protocol owners, participants, handoff, failure, cleanup, and public
or durable surfaces that may or may not change.>

## Durable constraint impact

<If the project maintains effective contracts, describe the actual proposed
delta. Otherwise identify the live baseline and any rule that may deserve a
durable home after cutover. Omit this section when no durable rule changes.>

## Acceptance and validation

<Evidence required for the claimed scope, including important limits that will
remain unrun or unsupported.>

## Stop and renegotiation conditions

<Evidence that must stop implementation or cutover and the decision authority
needed to change the accepted target.>

## Implementation notes

<Only real probes, semantic gates, unsafe intermediate states, or route facts
worth preserving. Ordinary plans belong in short-lived working context.>

## Decision and closure

<Acceptance, effective cutover or not-cut-over result, decisive evidence, and
current-authority updates.>
```

The meaningful distinctions are current versus proposed, accepted versus
effective, and cut over versus not cut over. A project does not need to adopt
these exact labels or a fixed lifecycle state machine.
