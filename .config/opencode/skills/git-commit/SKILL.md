---
name: git-commit
description: Load before running `git commit` or `git commit --amend`. Defines commit message language detection, self-contained and concise commit messages, subject/body formatting and length targets, Conventional Commits breaking-change markers (`!` and a `BREAKING CHANGE:` footer), multi-line commits via `-F` (never `-m`), and post-commit verification with `git log -1 --format=%B`.
---

# Git Commit Message Guidelines

Act as an experienced software engineer.
Based on the provided `git diff` or `git diff --cached`, create a commit message following the rules below.

## Basic Format

Strictly adhere to the following structure.

```
[Type]: [Subject] (Max 50 characters)

[Body] (Why this change was necessary, background, solution — concisely.
For length targets and line-wrapping rules, see "Keep the Body Concise"
and "Commit message language rules" below.)
```

## Execution Rules

These rules govern HOW the commit message is delivered to git, not its
content. They apply regardless of language or commit type.

- **Never use `-m` for multi-line bodies**: The `-m` flag stores its
  argument as a single line and will not wrap text automatically.
  For any commit with a body, write the full message (subject + blank
  line + body) to a file and pass it via `git commit -F <path>`.
  Short fixup commits with only a subject line may use `-m`.
  Also avoid stacking multiple `-m` flags for paragraphs; each `-m`
  argument is still stored unwrapped.
- **Temporary message file location**: When writing a message file for
  `-F`, use a path under `/tmp/` such as `/tmp/COMMIT_EDITMSG.txt` (or
  `/tmp/COMMIT_EDITMSG-<short-slug>.txt` when running multiple commits
  in parallel). This keeps the file outside the repository so it cannot
  be accidentally staged, and the OS clears `/tmp/` on reboot. Do not
  place the message file inside the working tree.
- **Show the exact message before committing**: Before running
  `git commit` or `git commit --amend`, output the exact commit message
  that will be passed to git as a fenced code block in an assistant
  message. For `-F`, show the file contents after the message file is
  written and before the commit command runs. This gives the user a
  chance to inspect the final subject, blank lines, wrapping, and body
  prose before the commit is created.
- **Verify after committing**: Immediately after `git commit`, run
  `git log -1 --format=%B` and visually confirm that:
  - Subject is on its own line, followed by a blank line.
  - Paragraph breaks are preserved as blank lines.
  - The body follows the wrapping rules in "Commit message language
    rules" below.
    If the wrapping is off or paragraphs become hard to read, amend with
    `git commit --amend -F <path>` using the corrected file (only if
    the commit has not been pushed; otherwise ask the user before
    force-pushing, except when following the `pr-review-response` skill,
    which pre-authorizes it).
- **Delete the message file after committing**: After verification passes,
  immediately delete the temporary message file with `rm <path>`. This prevents
  stale content from being accidentally reused in a future session.

## Consolidating multiple commits into one

Use this procedure when a PR branch must be reduced to a single commit
relative to its base branch before being opened (per the
`commit-granularity` rule; for a standalone PR the base is the target
remote's default ref, typically `origin/<default-branch>`; for a stacked
PR it is the parent layer branch), or whenever several work-in-progress
commits need to be folded into one.

- **Preferred path -- soft reset to base**: Run
  `git reset --soft $(git merge-base <base> HEAD)`, where `<base>` is the
  target remote's default ref for a standalone PR (for example,
  `origin/<default-branch>`; use the local default branch when there is no
  remote) or the parent layer branch for a stacked PR. This preserves the
  working tree and index while collapsing the previous commits. Reset to the
  merge-base rather than the remote tip so upstream commits that landed after
  the branch forked are not reverted by the consolidated commit. For a
  standalone PR, refresh `<base>` from the target remote first so a stale ref
  does not inflate the range. Then create the consolidated commit with a
  single `git commit -F <path>` using a message file.
- **Latest commit only -- amend**: When only the most recent commit
  needs to be updated (e.g., to absorb a small fixup), use
  `git commit --amend -F <path>`. Amend only commits that have not been
  pushed; otherwise follow the force-push confirmation rule below.
- **Never use interactive flags**: Do not use `git rebase -i`,
  `git add -i`, or any other `-i` based workflow. The shell available
  here is non-interactive and cannot drive these UIs.
- **Pushed branches require confirmation**: If the branch has already
  been pushed, the consolidated commit can only land via a force push.
  Ask the user before running `git push --force-with-lease`, and never
  force push to `main` / `master` without explicit approval. Exception:
  responses to PR review comments follow the `pr-review-response` skill,
  which pre-authorizes the force-push.
- **Verify afterward**: After the consolidation commit lands, run
  `git log <base>..HEAD --oneline` to confirm exactly one commit
  remains, then run the standard `git log -1 --format=%B` verification
  from the Execution Rules above.

## Type Definitions (Conventional Commits compliant)

Select the appropriate prefix based on the changes.

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only changes
- `style`: Formatting changes that do not affect code execution (white-space, semi-colons, etc.)
- `refactor`: Code restructuring without adding features or fixing bugs
- `perf`: Performance improvements
- `test`: Adding or correcting tests
- `chore`: Changes to the build process or tools

When the commit breaks backward compatibility of an artifact that a public
repository publishes, add `!` immediately after the type or scope. Whether a
change is breaking is decided by the `breaking-changes` rule; this skill only
defines how to mark it. See "Breaking Changes" below for the full format.

## Style Guide

- **Language**: English or Japanese (See "Commit message language rules" for more details)
- **Subject**:
  Do not add punctuation (such as ".") at the end.
  Use the imperative mood (English) or 体言止め (Japanese).
  Describe the action in the form of "do ~" or "fix ~" instead of the past tense.
- **Body**:
  Focus on "Why" rather than "What".
  Do not write what is obvious from the code; describe the intent and the scope of influence.
  Keep the body concise — short enough to read at a glance (see "Keep the Body Concise").
  Ensure the Body is written in natural prose that is easy for humans to understand, using punctuation appropriately.
  Besides, the body should be written in present tense, so you should write "implement A" instead of "implemented A".
  Do not report verification. Do not describe how the change was verified
  (e.g., "ran the tests", "confirmed behavior with ..."). Passing tests is a
  precondition for committing, so such statements add no information and even
  imply the commit may not pass. Include verification details only when the
  user explicitly asks for them.

## Breaking Changes

A commit that breaks backward compatibility of a published artifact (see the
`breaking-changes` rule) carries the marker in two places:

1. `!` immediately after the type or scope:
   `feat(api)!: drop the legacy v1 endpoint`.
2. A `BREAKING CHANGE:` footer after the body, separated from it by a blank
   line. The token is uppercase, followed by a colon and one space. State what
   breaks and how consumers migrate, in one to three sentences, wrapped with
   the same column rules as the body.

Keep the footer on its own paragraph; never fold it into the body. When one
commit contains independent breaks, write one footer for each. The footer is
part of the message format, so it does not replace the body's explanation of
why the change is needed.

```
feat(api)!: drop the legacy v1 endpoint

The v1 endpoint only mirrors /v2 and has seen no traffic since the deprecation
announced two releases ago, so keeping it doubles the maintenance of the
handler.

BREAKING CHANGE: The v1 endpoint is removed. Clients must call /v2 with the
same payload; the response shape is unchanged.
```

## Make the Commit Message Self-Contained

The commit message must stand on its own for a developer who has not read any
planning document, previous session transcript, or local notes. A future reader
should be able to understand the intent, background, scope, and relevant
relationship to other work by reading `git log` alone.

Do not explain the commit only with plan-local or session-local references such
as:

- `PR1`, `commit 2`, `step 2`, or similar numbering from a plan.
- `previous commit`, `next commit`, `first commit`, or similar order-only
  references.
- `part 2 of 3`, `stack 2/3`, or similar sequence-only descriptions.
- `phase 2`, `the earlier step`, or section numbers that only exist in a
  planning document.
- `as discussed`, `as agreed`, or similar references that require reading a
  previous conversation.

If you need to mention another existing commit, include all of the following:

- The short SHA, preferably with the commit subject.
- A 1-2 sentence explanation of what that commit completed, or is expected to
  complete.
- A clear statement of how this commit depends on, follows from, or supports
  that related commit.

Example:

```
fix: hide deleted users from admin responses

Commit `a1b2c3d` (`feat: add deleted_at to users`) added the column and shipped
the migration needed to represent soft-deleted users. This commit uses that
column in the admin read path so deleted users no longer appear in API
responses.
```

When the work is part of a phased rollout, describe this commit's role in domain
terms, not only by sequence number. For example, write "This commit wires the
already-created database column into the read API" rather than "This is phase 2
after the first commit".

### Avoid Environment-Specific Details

The message must also be independent of the author's environment, just as
it is independent of planning documents and session transcripts. Facts
that exist only on the author's machine are noise for every other reader
and age badly.

Do not include:

- Versions of tools, binaries, or dependencies installed on the author's
  machine (e.g., "CLI 1.17.1", "Node 22.3.0").
- Local filesystem paths, host or machine names, and personal setup
  details.

Version and environment facts stay only when a developer on another
machine could act on them, such as a supported runtime range, a
dependency upgrade target, an API version, or a version the code
explicitly targets or works around. When a real constraint depends on
the runtime, state it abstractly instead of naming the author's versions.

Bad: "The installed CLI 1.17.1 rejects the key, while Desktop 1.18.30
normalizes it."
Good: "The top-level key is rejected as unrecognized by some builds,
while the experimental key is normalized into the effective setting."

## Keep the Body Concise

Background is mandatory; brevity must come from tighter wording, never
from dropping the explanation. The body must cover, and only cover:

1. Why the change was needed (the problem and, when non-obvious, its cause).
2. What this commit does about it.
3. Impact, constraints, or scope that a future reader cannot infer from
   the diff.

Make it concise:

- One idea per sentence. Prefer two short sentences over one nested one.
- Do not restate the subject line without adding new information (its
  purpose or effect), and do not paraphrase the diff.
- Cut filler ("basically", "it should be noted that", "in order to") and
  vague qualifiers ("various", "several"); prefer concrete names and
  numbers.
- Length targets (blank lines included): English 3-8 wrapped lines at 72
  columns; Japanese 3-10 lines at 35-45 full-width characters per line.
  A shorter body is fine when the trio above is genuinely covered; never
  pad to reach the minimum.
- When the content does not fit, shorten the wording first. If fitting
  the target would force you to cut background, keep the background and
  exceed the target instead.
- Do not convert the prose into bullets to shorten it (see Anti-patterns).

## Commit message language rules

- **Detection**: Run `git log --oneline -10` and count the language of each
  commit message. Classify language based on the subject text after the
  Conventional Commits prefix (e.g., `feat: ログイン機能を追加` is Japanese).
  Ignore merge commits and bot-generated messages when counting.
  - If English messages are the majority, use **English**.
  - If Japanese messages are the majority, use **Japanese**.
  - If tied, default to **English**.
  - If the repository has fewer than 10 commits, evaluate all available commits.
    If there are no commits yet, check whether `README.md` is primarily written
    in Japanese; if so, use **Japanese**. Otherwise, default to **English**.
- **Mixed-history tie-breakers**: When the count is close (within one
  message of a tie, e.g., 4 vs 6 in the last 10) the raw majority is
  fragile and can flip on adjacent commits. In this case, fall back to
  these signals in order and pick the first decisive one:
  1. The language of the **most recent 3 non-merge, non-bot commits**.
     If they unanimously use one language, follow them.
  2. The primary language of `README.md` when one is detectable.
  3. The default — **English**.
  This avoids the message language flipping back and forth on a
  repository whose history is genuinely bilingual.
- **Formatting**: Regardless of the language, always follow the **Conventional Commits** format (feat, fix, etc.).
  - English: `feat: add login function`
  - Japanese: `feat: ログイン機能を追加`
- **Japanese style**:
  - **Subject**: Use 体言止め (noun phrase ending). Write "ログイン機能を追加" instead of "ログイン機能を追加します".
  - **Body**: Use です・ます調. Write "Aを実装します" instead of "Aを実装する".
- **Naturalization**: When writing a Japanese subject or body, apply the
  `naturalize-japanese` skill in its `本文のみモード` (return only the
  finished text; no change report) when available, to both the subject and
  body. The rules in this skill (体言止め, です・ます調, body wrapping) take
  precedence. Do not ask questions; leave uncertain points unchanged and
  mention them in the completion report, not in the commit message.
- **Body wrapping (authoritative)**:
  - English body lines: keep around 72 characters.
  - Japanese body lines: aim for around 35-45 full-width characters per
    line and keep each line within roughly 50 full-width characters as an
    upper bound. Because each full-width character occupies 2 columns,
    50 full-width characters already fills about 100 columns. Do not
    enforce a fixed narrow width such as 36 characters; preserve natural
    sentence and paragraph boundaries, and break lines at natural
    punctuation (。、) rather than mid-clause. If a line noticeably
    exceeds the upper bound, re-wrap it at the nearest natural break.
  - Keep mixed-language lines readable in common terminal widths, and
    preserve paragraph breaks as blank lines.

## Anti-patterns

- Vague messages like "Update file", "Fix bug", or "WIP" are prohibited.
- A body composed only of bullet points is prohibited. Explain the
  reasoning in prose so the "why" reads as natural sentences. Bullet
  points may be used to enumerate items (e.g., a list of affected
  modules or release-note-style entries) when they supplement, not
  replace, the prose explanation.
- Verification reports are prohibited: do not report how the change was
  verified (e.g., "ran the tests", "verified by running X", "this guarantees
  the behavior"); they add no value for future readers and imply the commit
  may not pass its tests. Include them only when the user explicitly asks.
  This does not prohibit describing the change itself, such as the tests added
  in a `test:` commit — only reporting the verification act/result is banned.
- Environment-specific details are prohibited: local tool versions,
  filesystem paths, host names, and other facts that describe only the
  author's machine (see "Avoid Environment-Specific Details").

## Examples

### Good Example

```
feat: Add validation to the user registration screen

Support inquiries about undelivered mail trace back to email addresses
that SMTP servers reject, yet the registration form accepts. This adds
format validation at registration to block such input.

Existing records with invalid addresses stay untouched; a separate fix
for them is planned.
```

### Good Japanese Example

各行を全角 35-45 文字程度で折り返し、上限の全角 50 文字を超えないように
している点に注目してください。句点・読点で自然に区切ることで、ターミナル
表示でも読みやすさが保たれます。

```
docs: 日本語コミット本文の整形ルール調整

一部のエージェントが利用するモデルによっては、日本語本文を極端に短い幅で
折り返してしまうことがあります。そのため、日本語本文は 36 文字固定で整形
するのをやめ、段落を自然な形で保つ方針に変更します。

件名の制約と英語本文の 72 桁目安は維持しつつ、日本語本文だけ可読性を
優先します。各行は全角 35-45 文字を目安にし、上限の全角 50 文字を
超えないようにします。

行が長くなりすぎる場合にだけ自然な句点位置で折り返し、説明の途中で
不自然に改行される状態を避けます。
```

### Bad Example (verbose)

The background is present, but the body repeats the subject, paraphrases
the diff, and pads with filler — long to read despite being informative:

```
feat: Add validation to the user registration screen

Basically, we are seeing an increase in inquiries about undelivered emails.
It should be noted that upon investigation, we found that some users are
entering email addresses in formats that are not accepted by SMTP servers.
In short, we were failing to prevent invalid email formats at the input
stage. In order to address this issue, we are introducing email format
validation to the user registration screen in order to prevent the
registration of invalid data. It should also be noted that, although some
existing records already contain invalid email addresses, this validation
is applied only during new user creation, and we plan to fix the existing
invalid email addresses separately at some point in the future.
```

### Bad Example

```
fix: WIP bugfix

(The content of the fix is unclear, and the reason for the fix is not written)
```

## Related References

Resolve every path below through `Reference Locations` in the core rules.

Load these on-demand references before preparing the commit:

- `~/.config/opencode/references/commit-granularity.md` for the one-commit,
  one-intent rule and commit health.
- `~/.config/opencode/references/breaking-changes.md` for breaking-change
  disclosure.
