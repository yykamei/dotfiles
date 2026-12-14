---
name: code-review
description: Load before reviewing a pull request or self-reviewing a local diff. Defines context gathering via `gh`/`git`, language-agnostic evaluation criteria, Critical/Warning/Suggestion classification, and the standard Markdown output format.
---

# Code Review Workflow

Guidelines for conducting effective code reviews on pull requests, local diffs,
and any code changes.

> **How this skill is used**: Load this skill directly in the main session
> whenever you perform a review -- the post-implementation self-review
> required by the Self-Review rule, reviewing a teammate's PR, or any manual
> review of a local diff. Also load the `no-metaprogramming` skill and flag
> violations. Security-specific findings are delegated to the
> `security-reviewer` subagent.

## Determine Review Target

Before starting a review, determine whether you are reviewing a **pull request**
or a **local diff** (e.g., self-review before committing). The information
gathering steps differ, but the review process, issue classification, and output
format are shared.

---

## Gathering Context

### For Pull Requests

Use these GitHub CLI commands to gather context before reviewing:

#### View PR Details

```bash
# View PR description, title, labels, and metadata
gh pr view <PR_NUMBER>

# View PR in specific format
gh pr view <PR_NUMBER> --json title,body,labels,author,baseRefName,headRefName
```

#### View Code Changes

```bash
# View the diff of changes
gh pr diff <PR_NUMBER>

# View diff with specific options
gh pr diff <PR_NUMBER> --color=always
```

#### View Commits

```bash
# List commits in the PR
gh pr view <PR_NUMBER> --json commits --jq '.commits[].messageHeadline'

# View detailed commit information via API
gh api repos/{owner}/{repo}/pulls/<PR_NUMBER>/commits
```

#### Check CI Status

```bash
# View CI check status
gh pr checks <PR_NUMBER>
```

#### View PR Comments

```bash
# View review comments
gh api repos/{owner}/{repo}/pulls/<PR_NUMBER>/comments

# View issue-style comments
gh api repos/{owner}/{repo}/issues/<PR_NUMBER>/comments
```

### For Local Diffs (Self-Review)

Use these git commands to gather changes before reviewing:

#### View Changed Files

```bash
# List files with uncommitted changes (staged + unstaged)
git diff HEAD --name-only

# List only staged files
git diff --staged --name-only

# List only unstaged files
git diff --name-only
```

#### View the Diff

```bash
# View all uncommitted changes (staged + unstaged)
git diff HEAD

# View only staged changes
git diff --staged

# View only unstaged changes
git diff
```

#### View Recent Commits (if reviewing commits not yet pushed)

```bash
# View commits ahead of the remote
git log @{u}..HEAD --oneline

# View diff of commits not yet pushed
git diff @{u}..HEAD
```

---

## Review Process

### 1. Understand Context

Before diving into code:

1. **For PRs**: Read the PR description, check linked issues, and review commit
   history
2. **For local diffs**: Recall the intent of the changes -- what problem is being
   solved and what approach was taken

### 2. Evaluate Code Changes

Review the diff with these language-agnostic criteria:

- **Correctness**: Does the code do what it claims to do?
- **Completeness**: Are all edge cases handled?
- **Clarity**: Is the code easy to understand?
- **Consistency**: Does it follow existing patterns in the codebase?
- **Single intent**: Does the change do one thing? Name the diff's intent in
  one sentence. If the sentence needs "and" to join unrelated goals, or the
  diff would be reverted for different reasons, the change mixes intents:
  propose splitting it into one PR per intent. A large mechanical change that
  serves a single intent is not a split candidate.
- **Testability**: Is the code testable? Are tests included?
- **Test quality**: Are there leftover scaffolding tests from TDD that
  should have been cleaned up? Flag as Warnings (see the IMPROVE phase
  in the `tdd-workflow` skill for cleanup guidance).

For comments added or changed by the diff, check **comment durability**:
the reason must remain true and non-obvious after the migration or version
that motivated it. A comment tied to a completed migration, a specific
version, or a convention that is becoming standard is **comment rot**.
Classify a stale or misleading comment as a Warning and an obsolete but
harmless one as a Suggestion. Do not flag a durable constraint that still
holds.

If the diff includes plain CSS files (`.css`), also load the `css` skill and
apply its guidance.

### 3. Evaluate Design Quality (Red Flags)

Check the diff for the following design Red Flags from John Ousterhout,
*A Philosophy of Software Design*. Only flag a Red Flag when the diff
**introduces or worsens** it; do not audit untouched code for pre-existing
issues.

- **Shallow Module**: an interface whose complexity rivals its
  implementation -- callers must understand internals to use it correctly.
- **Information Leakage**: a design decision (file format, protocol,
  schema, etc.) exposed in multiple modules; changing it requires editing
  otherwise unrelated files.
- **Temporal Decomposition**: modules split by execution-time order
  ("step 1 module", "step 2 module") rather than by the information they
  hide; call order is enforced only by convention.
- **Overexposure**: an interface demanding more parameters, members, or
  hooks than the common usage needs.
- **Pass-Through Method**: a method that does little but delegate to
  another method with a similar signature.
- **Hard-to-name Entity**: a module, class, or function that resists a clear
  one-phrase name, usually because its abstraction mixes responsibilities.
- **Comment Repeats Code**: a comment that merely restates what the code
  does -- a signal of missing abstraction.

Also flag **cosmetic decomposition** (a special form of Shallow Module):
functions split out only to satisfy line-count or complexity linters,
hiding no complexity. Detection cues: chains of single-caller methods that
would read as one continuous block when inlined, strained names, and
wrappers with near-identical signatures. Suggest inlining trivial
extractions; if a linter forces the split, suggest adjusting the linter
configuration rather than distorting the code.

Report this check in the mandatory **Design Quality** section of the output,
even when no Red Flag is found. The detection cues in the Software Design
Principles rule list the diff patterns that most often signal a Red Flag.

In self-review, structural design Red Flags are blocking Warnings; see
"Self-Review After Code Changes".

### 4. Review Metadata Quality (PR Only)

#### PR Description

Verify the PR description includes:

- **Background/Context**: Why is this change needed?
- **What changed**: Summary of the modifications
- **How to test**: Steps to verify the change (if applicable)
- **Related issues**: Links to tickets or issues

#### Commit Messages

Verify commit messages:

- Clearly describe the intent of each change
- Follow the project's commit message conventions
- Are atomic (one logical change per commit)

**Ideal**: One PR should contain one focused commit (squashed if necessary).

## Issue Classification

Categorize findings by severity:

### Critical Issues (Must Fix)

Issues that block merging:

- Security vulnerabilities
- Data loss or corruption risks
- Breaking changes without migration path
- Obvious bugs that will cause failures

### Warnings (Should Fix)

Issues that should be addressed:

- Performance problems
- Missing error handling
- Incomplete test coverage for critical paths
- Violations of established patterns
- Mixed intents: unrelated goals combined in one change; propose splitting it
  into one PR per intent (see "Single intent")
- Stale or misleading comments that would lead a reader to a wrong
  conclusion (comment rot)
- Leftover scaffolding tests from TDD (existence-only checks, redundant
  mock assertions, duplicates after refactoring)
- Structural design Red Flags (see "Evaluate Design Quality"):
  Information Leakage, Shallow Module, Temporal Decomposition, and
  cosmetic decomposition -- their fix cost grows the longer they remain.
  In self-review these are blocking (see "Self-Review After Code Changes").

### Suggestions (Nice to Have)

Improvements that enhance quality:

- Code style improvements
- Refactoring opportunities
- Documentation additions
- Obsolete but harmless comments whose reasoning is now obvious (comment rot)
- Minor optimizations
- Localized design Red Flags (see "Evaluate Design Quality"):
  Overexposure, Pass-Through Methods, Hard-to-name Entity, Comment Repeats
  Code

## Output Format

Structure review feedback as follows:

```markdown
## Code Review Summary

[1-2 sentence overall assessment]

## Critical Issues

[List critical issues or "None"]

### [Issue Title]

- **Location**: `file_path:line_number`
- **Problem**: [Description]
- **Impact**: [Why this matters]
- **Suggestion**: [How to fix]

## Warnings

[List warnings or "None"]

## Suggestions

[List suggestions or "None"]

## Design Quality

[One line stating that all Red Flags in "Evaluate Design Quality" were
checked and the result, for example: "All Red Flags checked: none
introduced." If one was found, it is listed above and referenced here.]

## Positive Highlights

[Optional: acknowledge good practices found in the code. Omit this
section entirely for trivial diffs where there is nothing distinctive
to highlight.]
```

## Review Principles

1. **Be constructive**: Offer solutions, not just criticism
2. **Be specific**: Point to exact locations and provide examples
3. **Be respectful**: Remember there's a person behind the code
4. **Prioritize**: Focus on important issues first
5. **Educate**: Explain why something is problematic
6. **Acknowledge good work**: Highlight well-written code

## Delegation

For specialized reviews, delegate to appropriate agents:

- **Security concerns**: Delegate to the `security-reviewer` agent (a
  security review orchestrator that dispatches nine per-perspective
  agents in parallel and returns one consolidated, cross-referenced
  report ending in a single `SECURITY_REVIEW:` verdict line). Pass the
  diff in the prompt; the orchestrator does not run git.
- **Architecture decisions**: Consider consulting domain experts
- **Performance critical code**: May need profiling or benchmarks

## Related References

Resolve every path below through `Reference Locations` in the core rules.

Load the on-demand references that match the review from
`~/.config/opencode/references/`:

- `~/.config/opencode/references/software-design.md` for design principles and
  Red Flags.
- `~/.config/opencode/references/self-review.md` for the post-implementation
  self-review workflow.
- `~/.config/opencode/references/code-comments.md` for comment durability and
  comment quality.
