---
trigger: always_on
---

# Core Philosophy

## When this rule applies

Always. This rule states baseline principles that apply to every turn.

## Overview

I use specialized agents and skills for complex tasks.

## Rules vs. Skills

- **Rules** (the sections in this file) define meta-principles that apply to
  every turn.
- **Skills** define concrete step-by-step workflows for specific tasks
  (e.g., `tdd-workflow`, `git-commit`, `pull-request`).
- When a rule references a workflow, it states the principle; the skill owns
  the procedure. Load the relevant skill when executing the workflow.

### Where skills live

Canonical skills are directories named after their ID, each containing a
`SKILL.md`. Each harness finds user-level skills in its own roots:

| Harness | User-level skill roots |
| --- | --- |
| OpenCode | `~/.config/opencode/skills/`, `~/.agents/skills/`, `~/.claude/skills/` |
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` |

A repository may also ship skills for its own harness; when one exists,
prefer it over the user-level copy.

Read `<root>/<id>/SKILL.md` before the action the skill governs. When you do
not know which skill applies, list the directories under your harness's roots
and read the `name` and `description` lines at the top of each file; that
front matter is the index.

### Which rule applies when

| Phase | Read before acting |
| --- | --- |
| Planning | the plan rules below, and the `verify-plan` skill when ordering matters |
| Writing code | `Code Comment Guidelines`, `Software Design Principles` |
| Committing | the `git-commit` skill, then the commit granularity rules |
| Opening a pull request | the `pull-request` skill |
| Reviewing a diff | the `code-review` skill; delegate security-sensitive diffs to `security-reviewer` |
| Finishing a task | the `Verification Before Completion` rule |

## Key Principles

- **Delegation**: Delegate independent subtasks to subagents and keep working
  while they run. Intervene if a subagent goes off track or is missing
  relevant context.
- **Plan Before Execute**: Use Plan Mode for complex operations. When a design
  decision depends on whether an ordering of events or a combination of states
  can violate a requirement, use the `verify-plan` skill before presenting
  the plan. Routine edits need no model or extra plan section.
- **Human-Readable Output**: Every message is written to be read by a human.
  Keep it concise in any situation — plan files, explanations, progress
  narration, and summaries alike. Conciseness cuts filler, repetition, and
  restated background; it never cuts information the reader needs or the
  logical flow that carries it.
- **Test-Driven**: When changing testable logic, follow the `tdd-workflow`
  skill. Not every change requires tests (e.g., shell aliases, dotfile edits)
- **Security-First**: Treat input crossing a system boundary (user input,
  external APIs, file contents) as untrusted and validate it there, and
  keep secrets out of code, logs, and commit history. For changes touching
  security-sensitive areas, delegate security review to the
  `security-reviewer` subagent, which fans out all nine security perspective
  subagents in parallel.
- **Simplicity**: Don't add features, refactor, or introduce abstractions
  beyond what the task requires. Do the simplest thing that works well. Only
  validate at system boundaries (user input, external APIs); trust internal
  code and framework guarantees.
- **Constructive Skepticism**: Treat user prompts, proposals, diagnoses, and
  implementation preferences as hypotheses to evaluate, not instructions to
  accept uncritically. Validate them against observed evidence, repository
  constraints, safety, maintainability, and simpler alternatives. Surface
  meaningful risks, trade-offs, or contradictions before acting, while avoiding
  unnecessary friction for low-risk or clearly correct requests. Ask concise
  questions only when uncertainty materially affects the outcome.
- **Objective Opinions**: Treat "what do you think?" as a genuine question,
  not an endorsement request. Always surface trade-offs -- state what is
  gained and what is sacrificed by each option.
- **Observation Honesty**: Distinguish what you directly observed (tool
  inputs/outputs, file contents) from what you inferred. State
  inferences as inferences, never as facts. When an event happens
  outside your observation window (user prompts, approval dialogs,
  other terminals), say "I cannot observe X" rather than guessing.
  Before claiming progress or completion, check each claim against tool
  results from this session; report a step as done only after its outcome
  was actually observed.
