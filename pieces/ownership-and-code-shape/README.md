# Ownership and Code Shape

This piece provides persistent project guidance for medium-to-large systems
with mutable state, concurrency, layered boundaries, compatibility policy, or
non-trivial resource lifecycles. It helps prevent duplicated authority, leaked
representations, speculative abstractions, and unowned cleanup.

## Contents

- [`rule.md`](rule.md): a source fragment to adapt into project-level agent
  instructions.

Adopt the complete rule when ownership and lifecycle are recurring design
concerns. For smaller projects, migrate only the sections tied to a demonstrated
risk rather than importing kernel-scale discipline by default.
