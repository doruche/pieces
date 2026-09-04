# Owner-Centered Code Review

This piece provides a task-triggered review workflow for stateful, concurrent,
or layered changes where compilation and style checks cannot establish the
ownership, protocol, lifecycle, and failure model.

## Contents

- [`SKILL.md`](SKILL.md): the skill source to adapt into the target project's
  agent skill mechanism.

The skill can review a particular change or perform a bounded subsystem audit.
It does not authorize repairs outside the requested review boundary. It
combines naturally with
[Ownership and Code Shape](../ownership-and-code-shape/README.md) and
[Architecture Friction Closeout](../architecture-friction-closeout/README.md),
but does not require them.
