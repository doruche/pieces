# Minimal Effective Contract Shape

This is a fallback example, not a required template. Follow the target
project's conventions when they exist. Rename, combine, reorder, or omit
sections as long as the relevant information obligations remain clear.

```markdown
# <Contract surface>

Scope: <what the contract governs>
Non-scope: <nearby behavior it deliberately does not govern>
Owner: <the state or protocol owner>
Participants: <other components and what they hold or must do>
Implementation locations: <current navigation, not normative layout>
Dependencies: <only the direct rules needed to interpret this surface>

## Ownership and handoff

<Describe state ownership, capabilities or snapshots held by non-owners,
publication or linearization, and failure or cleanup responsibility when these
are not locally obvious.>

## Effective rules

### <Addressable rule title>

Rule: <behavior consumers may rely on now>

Violation: <observable or structural evidence that the rule was broken>

Enforcement: <tests, assertions, review, runtime checks, or other evidence>

Source: <the effective change or baseline evidence>

## Current boundary

<Accepted gaps and validation limits that materially bound the claim.>
```

Stable rule IDs are optional. Use them only when real cross-document references
need identity that survives heading or file changes.
