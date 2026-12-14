---
trigger: on_demand
---

# Devin Compatibility

## When this rule applies

When operating in Devin.

## Rule

- Resolve every `~/.config/opencode/...` path through `Reference Locations` in
  the core rules; do not assume those paths exist on the Devin VM. Invoke
  skills through Devin's skill system.
- References to the `security-reviewer` OpenCode subagent are not executable
  in Devin cloud sessions. Use the `security-review` skill manually in the
  main session unless the user explicitly asks for a multi-session review.
- References to "Plan Mode" mean an explicit planning step in Devin. If Devin
  does not write a plan file automatically, do not invent one.
- OpenCode `agents/`, `commands/`, executable TypeScript plugins, themes,
  TUI settings, model selection, and permission settings do not drive Devin
  behavior.
