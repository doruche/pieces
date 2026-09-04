# Engineering Change Proposal

This piece provides lightweight change control for work whose semantic or
authority boundaries cannot safely be left to implementation-time judgment. An
Engineering Change Proposal (ECP) records the proposed target, protected
boundaries, acceptance, and decision rights; it is not a durable upfront
implementation plan.

Use an ECP when work changes or has not yet resolved ownership, cross-component
handoff, failure or cleanup, public behavior, compatibility, ABI, durable shared
rules, high-risk probes, unsafe intermediate states, or multiple independent
cutovers. Do not create one merely because a change spans many files, takes a
long time, or benefits from an ordinary implementation plan.

## Contents

- [`rule.md`](rule.md): persistent project policy for classifying and executing
  ECP-governed changes.
- [`SKILL.md`](SKILL.md): a workflow for drafting, reviewing, implementing, and
  closing ECPs.
- [`references/minimal-shape.md`](references/minimal-shape.md): a
  non-normative fallback shape for projects without an established format.

## Relationship to Effective Contracts

This piece does not require a formal contract system. An ECP can recover its
baseline from live code, tests, API documentation, and other current authority.

If the target project also adopts
[Effective Contract](../effective-contract/README.md), the ECP describes the
proposed contract delta. The effective contract remains unchanged until
validation and cutover complete, then becomes the sole current normative home;
the closed ECP remains provenance.

## Adoption

Adapt `rule.md` into project-level agent instructions and `SKILL.md` into the
target agent's skill mechanism. Reconcile both with existing change governance
instead of adding a parallel process. The reference shape is an example of the
minimum information worth recovering, not a form whose headings must be filled.
