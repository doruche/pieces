# Progressive Failure Debugging

This piece provides a task-triggered workflow for broad, noisy, repeated, or
mixed failure sets. It keeps symptoms, tentative signatures, hypotheses,
confirmed causes, fixes, and validation distinct while shrinking the problem
through representative batches.

## Contents

- [`SKILL.md`](SKILL.md): the skill source to adapt into the target project's
  agent skill mechanism.

Use it for batch or campaign debugging. A single narrow failure should normally
be investigated directly unless the evidence begins to spread.
