# Maintaining Pieces

This repository contains reusable guidance for working with capable software
engineering agents. Files under `pieces/` are source material. Only this root
file governs maintenance of the library.

## What belongs here

- Ask which decision a capable agent would make differently. Identify the
  failure prevented or the trade-off made visible.
- Prefer guidance about outcomes, authority, and evidence. Prescribe a method
  only when experience shows why it matters. Leave room for other sound
  approaches.
- Revisit guidance as models improve. Remove rules whose benefit no longer
  justifies the interruption, effort, or loss of discretion they introduce.
- Generalize from real work. Each piece must make sense without knowing the
  original project, a particular agent runtime, or any other piece. Make
  examples and evaluation cases self-contained.

## Structure

- Write in English. Keep the catalog in [README.md](README.md) current.
- Use `pieces/<name>/README.md` to explain when and how to adopt the piece.
  Personal instructions, shared project rules, and optional skills can have
  different audiences.
- Put standing policy in `rule.md` and task-specific guidance in `SKILL.md`.
  Each should work on its own once adopted. Keep the README focused on
  adoption and avoid repeating the guidance.
- Add `references/` or `evals/` only for concrete needs. Keep installation,
  synchronization, and management of adopted copies outside this library.
  Use Git history for retired material.

## Validation

- Read each affected piece as a whole and check for conflicting guidance.
- Check local links and discoverability from the catalog through each README.
- Run `git diff --check` and validate every added or changed `SKILL.md` with
  the available skill validator.
- When testing a decision, assess behavior on a realistic case. Accept
  different wording and solutions that satisfy the same obligations.
