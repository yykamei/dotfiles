---
trigger: always_on
---

# Devin Compatibility

## When this rule applies

When operating in Devin.

## Rule

- Invoke skills through Devin's skill system. Path references to
  `~/.config/opencode/skills/`, `~/.agents/skills/`, or `~/.claude/skills/`
  describe the canonical source layout, not paths to inspect in Devin.
- References to the `security-reviewer` OpenCode subagent are not executable
  in Devin cloud sessions. Use the `security-review` skill manually in the
  main session unless the user explicitly asks for a multi-session review.
- References to "Plan Mode" mean an explicit planning step in Devin. If Devin
  does not write a plan file automatically, do not invent one.
- OpenCode `agents/`, `commands/`, executable TypeScript plugins, themes,
  TUI settings, model selection, and permission settings do not drive Devin
  behavior.
