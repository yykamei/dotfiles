# dotfiles

My personal dotfiles.

## Shared agent configuration

Claude Code, OpenCode, and Devin use `.config/opencode/rules/`, `.config/opencode/references/`, and `.config/opencode/skills/` as the source of truth for their global settings.

```sh
python3 scripts/sync-agent-config.py
python3 scripts/link-agent-skills.py
```

Only the core rules in `.config/opencode/rules/` load every turn. Detailed rules live in `.config/opencode/references/` and load on demand through the table in `rules/routing.md` and the "Related References" sections of the skills. The single definition of how to resolve those paths for each harness is the `Reference Locations` section in the always-loaded core rules. Keep a rule in `rules/` only when it must apply to every turn; put task procedures and other detail in `references/`.

The sync script renders `.claude/CLAUDE.md` and `.config/opencode/.devin-plugin/instructions.md` from the same core rules. It also creates a relative symlink from each `.claude/skills/<name>` to `.config/opencode/skills/<name>`. This checkout manages `.claude/skills`, so keep any other skills elsewhere.

After editing a rule, reference, or skill, run `python3 scripts/sync-agent-config.py` before committing. Add a rule to `RULE_ORDER` and a reference to `REFERENCE_ORDER` in `scripts/agent_config.py`, and add the reference to `rules/routing.md` and the skills that use it. The generator rejects a directory whose files do not match its order and enforces the core budget of 200 lines and 16 KiB. Use `--check` to verify that the generated files and symlinks match their sources.

Devin can also load `.config/opencode` as a plugin. The plugin manifest lives in `.config/opencode/.devin-plugin/plugin.json`, and each file declares its `trigger` in the frontmatter (`always_on` for core rules, `on_demand` for references). The sync script strips this frontmatter when rendering instructions.

Run `python3 scripts/link-agent-skills.py` to create a relative symlink for each shared skill in both `~/.agents/skills` (for OpenCode) and `~/.claude/skills` (for Claude Code). The script handles existing entries as follows:

- It preserves unmanaged entries such as `find-skills`. If an unmanaged entry has the same name as a shared skill, the script reports an error and leaves the entry in place.
- It refuses to write if `~/.claude` or `~/.agents` is itself a symlink. An existing skill link must use a relative path, even if an absolute link resolves to the correct target.
- If a shared skill is deleted or renamed, `--check` reports stale links to it. Running the script in write mode removes those links. This also applies to intentionally dangling links to shared skills that do not yet exist. Aliases that point to existing shared skills are preserved.

Use `--check` to check the configuration without creating links. Exit code 0 means the configuration is in sync, 1 means there are differences, and 2 indicates an error.

Only run write mode in a checkout you trust. Run `--check` first to identify anything out of sync, then review the contents before generating files or links.

## Measuring always-loaded instructions

```sh
wc -lc .config/opencode/rules/*.md .claude/CLAUDE.md .config/opencode/.devin-plugin/instructions.md
```

The rule total is the core source; the generated files repeat it for Claude Code and Devin. Compare a revision with `git show <rev>:<path> | wc -lc`.
