---
trigger: always_on
---

# Commit and PR Granularity

## When this rule applies

When planning code changes, preparing commits, or opening pull requests.

## Rule

Every change ends in a pull request. Do NOT ask whether one is needed, and
never push commits to the default branch (`main` / `master`). Both rules are
waived only when the user explicitly says so in the current request. Otherwise
finish with a topic branch (never committing on the default branch), exactly
one commit per PR satisfying Granularity and Commit Health, and a PR per the
`pull-request` skill with the Draft Policy below.

## Draft Policy

Determine visibility with `gh repo view --json visibility -q .visibility`:

- **PUBLIC**: NEVER open as a draft, and only after self-review completes with
  no blocking findings and you are fully confident. If doubt remains, do NOT
  open it; report the concerns.
- **PRIVATE / INTERNAL**: ALWAYS open as a draft (`gh pr create --draft`), and
  mark it ready only when the user explicitly asks.

Apply this per layer for a stack.

## Granularity

1 PR = 1 commit relative to its base, so PR and commit criteria are identical.

- **1 logical change per unit.** No unrelated concerns.
- **Refactoring vs. feature addition**: MUST NOT share a commit.
- **Mechanical vs. semantic changes**: MUST NOT share a commit.
- **Test and implementation**: same commit.
- **Cross-file, single-purpose changes**: still one commit.
- **Revertability is the heuristic**: if reverting with the base present would
  not produce a coherent, deployable state, the commit is too large or too
  small. In a stack, revert top down.

### PR branches

- Squash merge is NOT assumed. A PR branch MUST contain exactly one commit
  relative to its base; for a stack the base is the layer below, and only the
  bottom targets the default branch.
- Consolidate intermediate commits before pushing (see `git-commit`).
- If already pushed, ask before force-pushing; `pr-review-response`
  pre-authorizes it.
- Measure the diff against Reviewable Size before opening; over the hard limit,
  split and stack when possible.

### Reviewable Size

- **Target** 400 changed lines; **hard limit** 600, the only gate. Over it a PR
  MUST NOT open until split into stacked layers (or independent PRs when
  stacking is impossible) or the user explicitly approves the exception.
- **Counted**: source, tests, configuration, documentation, and
  expected-behavior artifacts (fixtures, snapshots, golden files), even when
  generated or imported; this overrides the exclusions.
- **Excluded**: lockfiles, vendored code, binary assets, generated code and
  build output, imported third-party data; note material exclusions in the PR
  body, including binary ones with no line count.
- **Split along behavior boundaries**: never by file type, never between tests
  and their implementation, never a cohesive change only to hit the number.
- **Plan-time check**: estimate each PR's changed lines in the plan; over the
  hard limit, split before implementation, or record the user's approval when
  splitting would break cohesion. A plan-time approval replaces asking about
  the exception; record it in the plan and report it to the user, never in the
  PR body or commit message.

### Stacked Pull Requests

Keep one session's work in one PR only when it fits the budget. Do not split a
cohesive task just to create a stack; split when Granularity or Reviewable Size
requires it, and stack it when the branches can live in the receiving
repository.

- **Shape**: each PR targets the branch below; only the bottom targets the
  default branch. Cross-fork stacks are unsupported, so a fork contribution or
  a host that rejects stacks uses independent PRs.
- **1 layer = 1 PR = 1 commit.**
- **Order by dependency**: foundational changes at the bottom.
- **Bottom-up deployability**: each layer builds and passes tests on its base;
  deploy bottom up.
- **Merge bottom up**, whole chain or up to a chosen PR.

## Commit Health

Every commit MUST:

- **Build passes**: no compile errors, type errors, or lint failures.
- **Tests pass**: no broken intermediate states; test and implementation share
  the commit; under TDD the final commit MUST contain both; never commit a
  failing test alone.
- **Independently deployable**: no regressions, relative to its base (the
  default branch, or the layer below for a stack). Evaluate bottom-up; a stack
  layer must build, pass tests, and be revertible on its base.

## Changes That Require Isolation

These MUST be isolated in their own dedicated PR, separate from dependent code:
DB migrations, configuration schema changes, and API schema changes (OpenAPI,
GraphQL, protobuf, etc.).

When stacked, put them in the lowest layers, each in its own layer, ordered by
dependency (a DB migration below an API schema change); never share a layer
with dependent code. Merge and deploy them first. When not stacked, open each
as a preceding independent PR.

## Reflecting in Plans

Plan each step as one PR = one commit, enumerate every layer of a stack, and
state why stacking is not possible when using independent PRs, per the Plan
Structure rule. Titles are not required; any body placeholder MUST be resolved
before the PR opens.

## Related skills

Load `git-commit` before any commit message, including `git commit --amend`.
This rule governs granularity; the skill governs message content (language,
format, `-F`, post-commit verification). Both apply.
