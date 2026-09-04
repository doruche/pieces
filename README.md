# Pieces

This repository is a source library of reusable methods for agentic software
development. It collects guidance that has proved useful across my projects 
while keeping each project free to adopt and adapt only what it needs.

It is not a package manager. There is no installation, dependency resolution,
consumer registry, or update protocol. An agent or developer reads a piece,
migrates the relevant material into a target repository, and the target
repository then owns its copy.

## Pieces

A **piece** is the smallest independently understandable and selectively
adoptable unit of agentic-development methodology. A piece lives in
`pieces/<name>/` and has a `README.md` entry point. Depending on its purpose, it
may also contain:

- `rule.md`: persistent policy intended to be adapted into project-level agent
  instructions;
- `SKILL.md`: a task-triggered workflow intended to be adapted into the target
  agent's skill mechanism;
- `references/`: optional detail or non-normative output shapes read only when
  relevant;
- `evals/`: behavioral regression cases added only when real feedback justifies
  preserving one.

The directory is the piece's identity, the filesystem is its inventory, and
Git is its version history. Pieces do not have manifests, release statuses, or
machine-resolved dependencies.

Piece files have distinct roles. The README explains applicability, adoption,
and relationships. A rule contains persistent normative constraints. A skill
contains operational decision guidance for a particular kind of task.
References illustrate or deepen the method without imposing a project-wide
document schema. A skill may restate a critical authority or safety boundary
when it must remain usable without the rule payload, but it should not duplicate
the rule as a second full policy document.

## Catalog

- [Ownership and Code Shape](pieces/ownership-and-code-shape/README.md): keep
  behavioral facts, transitions, boundaries, and cleanup under coherent
  ownership.
- [Architecture Friction Closeout](pieces/architecture-friction-closeout/README.md):
  inspect completed work for implementation pressure that distorted the
  architecture.
- [Owner-Centered Code Review](pieces/owner-centered-code-review/README.md):
  review stateful or cross-boundary changes through ownership, protocol,
  lifecycle, and failure semantics.
- [Progressive Failure Debugging](pieces/progressive-failure-debugging/README.md):
  debug broad or mixed failure sets through representative batches and
  failure-set diffs.
- [Effective Contract](pieces/effective-contract/README.md): maintain the
  current effective shared rules without turning contracts into a repository
  encyclopedia.
- [Engineering Change Proposal](pieces/engineering-change-proposal/README.md):
  control consequential semantic changes without treating an upfront
  implementation plan as durable authority.

## Adoption

Read the selected piece's README and the target repository's existing
instructions before migrating anything. Preserve the piece's semantic
constraints, but adapt terminology, paths, document locations, validation, and
agent-specific packaging to the target project. Omit payloads the target does
not need.

A source piece is inert in this repository. Its `rule.md` does not govern work
here, and its `SKILL.md` is not installed merely because it is tracked here.
Only this repository's root `AGENTS.md` governs maintenance of the library.

## Maintenance

Improve a piece from concrete evidence obtained in real project work. Identify
which decision rule failed, change the narrowest relevant piece, and add a
behavioral eval only when the failure is worth preserving. Prefer deleting
guidance that no longer changes agent decisions over accumulating rules for
historical model weaknesses.

The main branch represents the current recommended source. Git preserves the
history; this repository does not maintain compatibility notes for copies that
other projects previously adopted.
