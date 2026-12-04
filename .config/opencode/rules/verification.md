---
trigger: always_on
---

# Verification Before Completion

## When this rule applies

When reporting a task as done, whether the change is code, tests,
configuration, documentation, or an investigation.

## Rule

State what you ran and what you observed. A build, a passing suite that does
not cover the changed behavior, a diff you read, and a subagent's report are
not evidence that the change works.

- Run the check that exercises the changed behavior, and quote the command,
  its exit status, and the relevant output. Keep the quote short.
- When the change has no automated check, state the steps you performed and
  the observed result so the reader can repeat them.
- When a subagent did the work, run the check yourself or have the subagent
  paste its output. Do not relay its conclusion as your own observation.
- When a check cannot run here, say what is unverified and what the reader
  must run. Never imply that a skipped check passed.
- When the same check will recur, make it a script or a repository command
  instead of repeating the manual steps.

## Not evidence

- "It compiles", a linter pass, or an existing test suite that does not
  exercise the change.
- A diff you wrote or reviewed without executing it.
- A file's timestamp, a cached result, or an earlier run of a different
  version.
- A subagent's self-report or summary.

## Evidence by task type

| Task | Evidence |
| --- | --- |
| Bug fix | The original failure reproduced before the fix, and the same case passing after, on the same surface |
| Feature or behavior change | The new behavior exercised through its real entry point, with the input and the observed output |
| Refactor | The same checks passing before and after the change, plus what shows the observable behavior is unchanged |
| Performance | Before and after measured on the same workload, with what limits the number and the repeats that rule out noise |
| Dependency or configuration change | The command that consumes the new setting, plus the validation or lock output |
| Generated file | The generator's own check, such as `--check`, and its exit status |
