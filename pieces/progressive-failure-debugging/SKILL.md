---
name: progressive-failure-debugging
description: Triage and debug broad, noisy, repeated, or mixed failure sets by building a shallow symptom index, testing a small representative batch, comparing failure-set changes, and reclustering. Use when premature root-cause grouping or testcase-by-testcase patching would mislead the work; skip the full workflow for a single narrow failure unless evidence starts spreading.
---

# Progressive Failure Debugging

Turn a large or ambiguous failure set into progressively stronger evidence. Keep symptom, failure signature, hypothesis, confirmed root cause, fix, and validation distinct throughout the work.

Respect the requested task boundary. Diagnosis does not authorize a code change, and a local fix does not authorize changing an accepted target, interface, ownership model, or validation standard.

## Choose the Smallest Useful Scale

- **Narrow failure:** one testcase, one panic, or one obvious error path. Investigate directly; do not create a campaign archive unless the evidence spreads.
- **Batch failure:** several cases or one recurring observable signature. Build a lightweight failure index and investigate one to three representatives.
- **Campaign failure:** broad suite fallout, long or mixed logs, several environments or architectures, or repeated inconclusive fixes. Preserve a durable working index when the task calls for it and run the full progressive loop.

Do not create process documents merely because this skill is active. Persist scratch evidence only when it would otherwise be lost or when the user requested a durable investigation record. Keep raw logs and tentative hypotheses out of public project documentation by default.

## Progressive Loop

### 1. Normalize the evidence

- Start from the exact inputs, commands, versions, environments, and logs supplied by the user or produced within the authorized task.
- Separate multiple runs before comparing them. Slice logs by run, case, process, phase, or restart boundary when repeated identifiers could conflate unrelated events.
- Preserve the first actionable failure and distinguish it from cascading errors, wrapper failures, and stale artifacts.
- Read the local testcase, caller, or contract before inferring behavior from a test name or error label.

### 2. Build a shallow failure index

Group by observable signature, such as:

- panic, assertion, exception, or error site;
- returned error, signal, exit status, or timeout phase;
- operation, subsystem, call path, environment, version, or architecture;
- stable log marker or state transition immediately preceding failure.

Call these groups **tentative signatures**, not root-cause families. The first index should be cheap and broad enough to select useful samples, not a full analysis of every case.

### 3. Select a representative batch

Choose one to three cases from the same or adjacent signatures. Prefer cases with clear evidence, high user impact, low environmental noise, or strong overlap in the suspected path.

Before investigating, state:

- why each case is representative;
- what observation would merge two groups;
- what observation would split a group;
- what would falsify the leading hypothesis.

### 4. Debug toward an invariant

- Establish expected behavior from the live contract, implementation, testcase, or a reliable version-pinned reference.
- Form a causal hypothesis with a falsification condition.
- Identify the violated invariant: input contract, ownership rule, state transition, ordering, lifetime, resource accounting, compatibility behavior, or orchestration boundary.
- Seek the smallest explanation that accounts for the representative cases and the observed state, not merely a patch that changes their expected output.
- When evidence is indirect, request or produce the smallest useful log, trace, assertion, source inspection, or rerun instead of overstating certainty.

If implementation is authorized, repair the violated rule at its owner. Avoid testcase-name checks, environment-specific branches without a real contract, weakened assertions, hidden failures, or broad fallbacks that merely reduce the visible failure count.

### 5. Validate with a failure-set diff

Rerun the representatives and the smallest relevant regression set. Record three sets:

- failures that disappeared;
- failures that remained;
- failures that newly appeared or changed signature.

Interpret the delta:

- Different-looking failures disappearing together is evidence that their groups may share a cause.
- Only the edited testcase passing, without an explanation for adjacent cases, is a case-hacking warning.
- A changed signature may mean the first blocker was removed rather than the overall defect being fixed.
- Newly failing cases may expose a regression, a previously masked path, or unstable test conditions; distinguish these before expanding the fix.

Do not claim a broader repair than the rerun and causal model support.

### 6. Recluster and repeat

After a material failure-count drop, a disproved hypothesis, several local fixes, or a change in dominant signatures:

- rebuild the shallow index from the remaining evidence;
- merge or split groups based on observed deltas;
- discard stale classifications that no longer predict behavior;
- select the next smallest representative batch.

When local fixes stop paying off, perform a broader analysis over the now-smaller remainder rather than returning to whole-log speculation.

## Durable Evidence, When Needed

For a campaign that needs to survive the current session, use a private or explicitly authorized scratch location with a small shape such as:

```text
<debug-area>/<date-or-run>-<short-slug>/
  README.md
  failure-index.md
  logs/
```

Keep the entry page short: status, input evidence, current signatures, leading hypothesis, falsification condition, next validation, and intended write-back. Do not make private paths a dependency of public project documentation.

Write stable conclusions back to the narrowest owner:

- code comments or tests for a local invariant;
- a change or decision record for a reusable, non-obvious conclusion;
- an active issue register for behavior that should work but remains broken;
- a limitations register for an explicitly accepted capability gap;
- the owning design or contract only when its effective rule actually changes.

Summarize decisive evidence; do not publish raw logs by default. State whether validation was agent-run, user-run, or not run.

## Stop Conditions

Stop and report rather than silently continuing when:

- the evidence requires changing the accepted target, public behavior, state owner, compatibility contract, or validation claim;
- reproduction depends on unavailable credentials, privileged environments, private data, or user-run hardware evidence;
- the proposed workaround would hide an unsupported behavior or introduce a temporary bridge without observability and an exit condition;
- the remaining evidence cannot distinguish competing root causes and a specific additional observation is required.

## Output

Report the current stage of certainty using the exact distinctions below:

- **Symptom:** what was observed.
- **Failure signature:** how related observations were provisionally grouped.
- **Hypothesis:** the proposed cause and falsification condition.
- **Confirmed root cause:** the evidence that closed competing explanations.
- **Fix:** the repaired invariant and its owner, if implementation was authorized.
- **Validation:** before/after failure-set delta and the scope it proves.
- **Residual risk:** what remains uncertain and the smallest next validation step.
