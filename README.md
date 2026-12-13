# dotfiles

My personal dotfiles.

## Shared agent configuration

Claude Code and OpenCode use `.config/opencode/rules/` and `.config/opencode/skills/` as the source of truth for their global settings.

```sh
python3 scripts/sync-agent-config.py
python3 scripts/link-agent-skills.py
```

The sync script generates `.claude/CLAUDE.md` from the rules. It also creates a relative symlink from each `.claude/skills/<name>` to `.config/opencode/skills/<name>`. This checkout manages `.claude/skills`, so keep any other skills elsewhere.

After editing a rule or skill, run `python3 scripts/sync-agent-config.py` before committing. When adding a rule, include it in `RULE_ORDER` in `scripts/agent_config.py`. Use `--check` to verify that the generated files and symlinks match their sources.

Devin can also load `.config/opencode` as a plugin. The plugin manifest lives in `.config/opencode/.devin-plugin/plugin.json`, and each rule declares its `trigger` in the frontmatter. The sync script strips this frontmatter when generating instructions for Claude Code.

Run `python3 scripts/link-agent-skills.py` to create a relative symlink for each shared skill in both `~/.agents/skills` (for OpenCode) and `~/.claude/skills` (for Claude Code). The script handles existing entries as follows:

- It preserves unmanaged entries such as `find-skills`. If an unmanaged entry has the same name as a shared skill, the script reports an error and leaves the entry in place.
- It refuses to write if `~/.claude` or `~/.agents` is itself a symlink. An existing skill link must use a relative path, even if an absolute link resolves to the correct target.
- If a shared skill is deleted or renamed, `--check` reports stale links to it. Running the script in write mode removes those links. This also applies to intentionally dangling links to shared skills that do not yet exist. Aliases that point to existing shared skills are preserved.

Use `--check` to check the configuration without creating links. Exit code 0 means the configuration is in sync, 1 means there are differences, and 2 indicates an error.

Only run write mode in a checkout you trust. Run `--check` first to identify anything out of sync, then review the contents before generating files or links.
