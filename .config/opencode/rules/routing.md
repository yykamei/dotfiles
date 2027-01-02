---
trigger: always_on
---

# Rule Routing

Only the core rules load every turn. Read this table at the start of a task and
open the listed files from the shared `references/` tree before acting; resolve
the paths through `Reference Locations` in the core rules. The skills column
names the workflow skills to load for the same situation.

| Situation | References | Skills |
| --- | --- | --- |
| Planning a change | `~/.config/opencode/references/plan-structure.md`, `~/.config/opencode/references/design-gate.md`, `~/.config/opencode/references/plan-output-path.md`, `~/.config/opencode/references/plan-skill-rules.md` | `verify-plan` |
| Planning or reviewing a PBI | `~/.config/opencode/references/external-release-tasks.md` | |
| Starting work in a Git repository | `~/.config/opencode/references/git-startup.md` | |
| Writing or changing code | `~/.config/opencode/references/code-comments.md`, `~/.config/opencode/references/software-design.md` | `no-metaprogramming`, `object-modeling` |
| Implementing testable logic | `~/.config/opencode/references/verification.md` | `tdd-workflow` |
| Reviewing a diff or pull request | `~/.config/opencode/references/software-design.md`, `~/.config/opencode/references/self-review.md`, `~/.config/opencode/references/code-comments.md` | `code-review`, `security-review` |
| Committing | `~/.config/opencode/references/commit-granularity.md`, `~/.config/opencode/references/breaking-changes.md` | `git-commit` |
| Opening or editing a pull request | `~/.config/opencode/references/commit-granularity.md`, `~/.config/opencode/references/breaking-changes.md`, `~/.config/opencode/references/public-private-boundary.md` | `pull-request` |
| Responding to review comments | `~/.config/opencode/references/commit-granularity.md` | `pr-review-response` |
| Changing a public artifact | `~/.config/opencode/references/breaking-changes.md`, `~/.config/opencode/references/public-private-boundary.md` | |
| Contributing to an OSS repository | `~/.config/opencode/references/oss-diff-review.md`, `~/.config/opencode/references/public-private-boundary.md` | `code-review`, `security-review` |
| Publishing text or artifacts | `~/.config/opencode/references/public-private-boundary.md`, `~/.config/opencode/references/markdown-fence-safety.md` | `naturalize-japanese` |
| Asking the user a question | `~/.config/opencode/references/question-batching.md` | |
| Reporting a task as done | `~/.config/opencode/references/verification.md` | |
| Running in Devin | `~/.config/opencode/references/devin-compat.md` | |

When a reference tells you to follow a skill, load that skill through the
harness's skill mechanism, or read its `SKILL.md` directly when the harness has
no skill tool.
