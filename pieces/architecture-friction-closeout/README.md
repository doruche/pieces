# Architecture Friction Closeout

This piece adds a bounded closeout review for meaningful changes that can alter
state ownership, subsystem boundaries, public interfaces, compatibility,
concurrency, or resource lifetime. Its purpose is to catch concrete distortion
caused by implementation pressure, not to demand an architecture report for
every patch.

## Contents

- [`rule.md`](rule.md): a source fragment to adapt into project-level agent
  instructions.

It combines naturally with
[Ownership and Code Shape](../ownership-and-code-shape/README.md) and
[Owner-Centered Code Review](../owner-centered-code-review/README.md), but it is
independently usable.
