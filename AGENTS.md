# Repository Purpose

This is a source library of independently adoptable agentic-development
methodology. It does not install, synchronize, or manage the copies adopted by
other repositories.

Files under `pieces/` are source material, not active instructions for work in
this repository. In particular, a piece's `rule.md` is inert here unless this
root file explicitly adopts the same rule.

# Maintenance Rules

- Write reusable source material in English. Do not maintain parallel
  translations.
- Treat `pieces/<name>/` as the adoption boundary and `README.md` as its only
  required entry point.
- Add `rule.md`, `SKILL.md`, `references/`, or `evals/` only when that payload
  has a concrete role. Do not create empty scaffolding.
- Keep roles distinct: README explains adoption and relationships, rules hold
  persistent project policy, skills hold task-triggered workflows, and
  references are non-normative supporting material. A self-contained skill may
  repeat a critical authority or safety boundary, but not an entire rule by
  default.
- Make each piece independently understandable and useful. Describe optional
  combinations in prose; do not introduce dependency metadata without a real
  machine consumer.
- Assume capable agents. Preserve guidance that changes decisions, protects a
  non-obvious invariant, or prevents a demonstrated failure; remove generic
  advice and speculative completeness.
- Adapt lessons from source projects into project-neutral rules. Do not retain
  private paths, repository-specific commands, local artifact names, or
  unexplained vocabulary.
- Improve the narrowest relevant piece when real usage supplies new evidence.
  Do not append a universal rule for every isolated failure.
- Do not add manifests, installers, synchronization machinery, generated
  catalogs, or a tool project until a concrete repeated need justifies them.
- Use Git history for evolution. The main branch is the current recommendation;
  no compatibility work is required for material copied into other projects.

# Validation

For every change:

- review the affected piece as a whole for duplicated or conflicting guidance;
- check links and ensure referenced files are discoverable from their caller;
- run `git diff --check`;
- validate every added or changed `SKILL.md` with the available skill validator;
- test behavior rather than fixed wording when a meaningful evaluation is
  warranted.
