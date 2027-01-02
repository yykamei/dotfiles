---
trigger: on_demand
---

# External Release Tasks

## When this rule applies

Use this rule when creating, planning, reviewing, or splitting PBI acceptance
criteria and dependencies, and when reviewing an implementation diff.

## Definition of Human-Only External Release Work

Human-only external release work is work that an agent or worker cannot complete
through repository changes alone and that requires an operation on an external
environment or publication boundary. Examples include:

- publishing to an external registry (npm, RubyGems, PyPI, container registries,
  and so on)
- deploying to production or an external environment, or performing a release
- publishing external-facing artifacts, settings, store pages, or changing their
  visibility
- publication actions that require a human's credentials or approval

Ordinary implementation, builds, tests, local verification, and opening a pull
request are not external release work. Treating them as human tasks delays
delivery, so only external release work is handled as a human task.

## Detection

During planning, plan review, PBI creation and splitting, and PR review, inspect
every acceptance criterion and dependency for human-only external release work.

- `pbi-planner` inspects acceptance criteria and dependencies before planning.
- `pbi-plan-reviewer` confirms before approving that external release work is
  detected and made explicit in the acceptance criteria and plan.
- The `pbi-create` skill inspects acceptance criteria, dependencies, split
  proposals, and output content in Phases 2 through 4.
- `pbi-splitter` inspects the parent PBI's acceptance criteria and dependencies
  before assigning them to child PBIs.
- `pbi-pr-reviewer` checks when comparing the implementation diff with the plan
  that external release work stays explicit as a human task and is not treated
  as complete by the implementation.

## Marking as a Human Task

Mark detected external release work in the acceptance criteria or
`## 依存関係` (Dependencies) using the following form, so it is distinct from
ordinary criteria:

```markdown
- [ ] [人間タスク] <task>
```

State the target, environment, verification method, and publication boundary in
the task description. Example:
`- [ ] [人間タスク] Publish version 1.2.0 of the package to the npm registry and confirm the contents on the published page.`

- When included in acceptance criteria, write it in the original PBI's
  `# 受入基準` (Acceptance Criteria) as a checkbox item like other criteria.
- When separated as work on a dependency, write the `[人間タスク]` item in the
  dependent PBI's `## 依存関係` along with the dependency's PBI name.
- A human checks the checkbox when the work is complete. Agents and workers
  never check it automatically.
- Do not leave the procedure or publication boundary ambiguous; leave the target
  and steps that a human must confirm. Do not omit human approval or
  confirmation.

## Dependency Gate While External Release Work Is Incomplete

When a dependency PBI has an unchecked `[人間タスク]`, treat that PBI as not
complete. A dependent PBI must not start until the external release work is
complete and checked by a human.

- If a dependency's `[人間タスク]` is unchecked or incomplete, `pbi-planner` does
  not proceed with planning and outputs only the existing `BLOCKED: <reason>`.
- If a dependency's `[人間タスク]` is unchecked and the plan would start the
  dependent PBI, `pbi-plan-reviewer` does not approve it and returns the existing
  `PLAN_REVIEW: REVISE`.
- If a dependency is incomplete, `pbi-splitter` outputs the existing
  `BLOCKED: <reason>`.
- `pbi-pr-reviewer` decides within the existing `PR_REVIEW: APPROVE`,
  `PR_REVIEW: REVISE`, and `PR_REVIEW: ERROR` verdicts.
- No agent adds a new verdict or output format.

## Keeping the Original PBI's Acceptance Criteria

Even when external release work is separated into another PBI or a dependency
task, keep acceptance criteria that let a worker verify the implementation
deliverables of the original PBI. For example, keep verifiable criteria such as:

- the package or artifact to be released builds and passes tests;
- the release procedure, target version, and publication destination can be
  confirmed;
- the contents of the artifact before publication can be confirmed.

When separating work, confirm that every original acceptance criterion is
assigned to the original PBI or a split PBI without omission. Do not remove or
weaken an original acceptance criterion just because external release work was
separated, and do not make it unverifiable. Keep the separated external release
work in a verifiable form that a human can confirm as well.
