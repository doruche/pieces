---
name: owner-centered-review
description: Review a change or subsystem for conflicting state ownership, unsafe handoffs, or lifecycle failures. Use for focused reviews of these risks. Skip routine implementation and style checks.
---

# Owner-Centered Review

Stay within the requested review scope. Leave the implementation unchanged
unless repairs were also requested.

Anchor the review in an observable obligation. Trace the paths that can
establish or break it, including callers on either side of a handoff. Use
the questions that matter for this change.

## Who can decide?

Which value actually drives a transition? Can a stale snapshot, diagnostic
field, or caller with access to private state make a competing decision?
For replicated state, check the reconciliation rule and what readers may
assume before convergence. Multiple copies alone establish no defect.

## When does responsibility move?

Find the operation that makes a result visible or transfers responsibility.
If cancellation, failure, or teardown occurs on either side, who still owes
completion, notification, rollback, or cleanup? Look for a concrete sequence
that loses work, releases a resource twice, or leaves someone waiting.

## What does the extra machinery protect?

Trace a new retry, mirror, fallback, or coordination layer to the race,
compatibility promise, or other obligation it serves. Flag architectural
friction when the design already violates an obligation or obstructs a
specific accepted change. Check that any simpler alternative preserves
failure and cleanup behavior.

## What does the evidence prove?

Check whether tests reach the disputed state and observe the claimed
outcome. For example, a delay before cancellation cannot establish that a
request was registered. A missing observation limits the claim, even when
the implementation may be correct.

Lead with the consequence of each finding. Cite the relevant path and show
how the failure occurs. If evidence is incomplete, identify the missing
observation. Omit stylistic preferences and speculative redesigns. If no
defect is supported, say so and mention any material limits of the review.
