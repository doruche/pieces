# Effective Contract

This piece helps a project maintain the shared rules that are effective now.
It separates current truth from proposed change, records only constraints that
deserve reuse across changes or boundaries, and keeps implementation detail and
historical discussion out of the normative layer.

Use it when a project has durable owner, interface, ABI, lifecycle, failure, or
cross-component rules that future work must be able to find. Do not introduce a
contract system merely to document local functions, mirror source code, or
catalog an entire repository.

## Contents

- [`rule.md`](rule.md): persistent policy for projects that maintain effective
  contracts.
- [`SKILL.md`](SKILL.md): a workflow for extracting, writing, reviewing, and
  changing effective contracts.
- [`references/minimal-shape.md`](references/minimal-shape.md): a
  non-normative fallback shape for projects without an established format.

## Relationship to Engineering Change Proposals

This piece works independently. An effective rule can be extracted from live
code and tests without an Engineering Change Proposal (ECP), and a project may
use ECPs without maintaining formal contracts.

When both pieces are adopted, an ECP describes a proposed delta while the
contract continues to describe the effective baseline. The contract changes
only after the proposal's validation and cutover complete. The closed ECP may
remain as provenance, but it does not remain a second current authority.

## Adoption

Adapt `rule.md` into the target project's persistent agent instructions. Adapt
`SKILL.md` into its skill mechanism if agents will create or review contract
documents. Treat the reference shape as an example of information obligations,
not a required template or heading set.
