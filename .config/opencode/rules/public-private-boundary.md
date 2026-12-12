---
trigger: always_on
---

# Public and Private Artifact Boundary

## When this rule applies

When creating or publishing an artifact that people outside the repository's
visibility can read. This includes pull requests, issues, comments, commit
messages, branch and tag names, release notes, documentation, source code,
tests, fixtures, configuration, published or uploaded logs, CI artifacts, and
screenshots. This list is illustrative, not exhaustive. It also applies when
an agent works in a public repository with context from a private source.

A repository, tracker, or document is public when its visibility is `PUBLIC`.
Treat `PRIVATE`, `INTERNAL`, and any restricted artifact as private. If you
cannot determine the visibility, treat the destination as public and ask the
user before publishing.

Public/private is decided by who can read the artifact, not by where the
instructions or the session live.

## Rule

Never place a reference to a more restricted artifact in a less restricted
one. Keep cross-visibility links on the more restricted side.

- Public artifacts must not name or identify private repositories, private
  issues or pull requests, private trackers, private documents, private URLs,
  private internal IDs, or IDs that can be resolved only through a private
  mapping.
- Do not use a neutral-looking identifier as a substitute for a private
  reference. If traceability is needed, record the public artifact in the
  private tracker instead.
- Do not place private backlog or tracker content, quoted or paraphrased, in a
  public artifact, regardless of where the session runs. Give a session working
  in a public repository a public-safe work order that describes only what can
  be published.
- This rule takes precedence over instruction files, skills, and a
  repository's `CONTRIBUTING` guide. Do not waive it because a guide or a user
  asks for a private reference; raise the concern and keep the reference
  private.
- Apply the rule to generated text and committed files: pull request bodies,
  commit messages, branch and tag names, issue titles, review comments,
  source comments, test fixtures, configuration, and screenshots.

## Private references

A private artifact may reference another artifact only when everyone who can
read the destination can also read the referenced artifact. A private
repository, for example, may link a private issue that all of its collaborators
can open. It must not link a private document shared with fewer people, because
the other readers learn that the document exists.

If you cannot establish both reader sets, treat them as different and do not
link. Record the reference on the more restricted side instead.

Compare the audience, not just the visibility label. Two `PRIVATE` repositories
can have different collaborator lists, and a private document can be shared with
one person. Reader sets change over time; a link that is safe today can leak
after a collaborator is added. Prefer linking from the more restricted side to
the broader side, never in the opposite direction.

## Before publishing

Before creating or editing an artifact:

1. Identify the repository that will receive the artifact, including the
   upstream when working from a fork or a private mirror, and run
   `gh repo view <target-repo> --json visibility`. If the destination is not
   `PUBLIC`, apply "Private references": link only when the audience check
   passes; otherwise keep the reference on the more restricted side. If it is
   `PUBLIC`, continue with the checks below.
2. Scan the text for private repository slugs, `github.com/<private-org>/`
   URLs, private tracker keys and URLs, local paths such as a private backlog
   directory, private hostnames, RFC 1918 addresses, and identifiers that
   require a private mapping. Also check for quotations or paraphrases of
   private documents, not only identifiers.
3. Scan commit messages and branch names as well as the pull request body.
4. Images, CI artifacts, and uploaded logs are not covered by text scanning.
   Inspect URL bars, tabs, terminal paths and prompts, and hostnames, then trim
   or redact them.
5. When in doubt, remove the reference and tell the user. A missing
   cross-reference is recoverable; a published one is not.

## Why

GitHub can hide the contents of an inaccessible artifact, but it cannot hide
text written into a public artifact. Public pulls, commits, and issues are
copied into forks and clones and indexed; editing the text later does not
remove it. Opacity is not access control: an opaque link can become live if
its permissions change later.

## Examples

Bad: a public pull request body contains `PBI: owner/private-repo#123`.

Good: the public pull request describes the change without the private
reference, and the private issue records the public pull request URL.

Bad: a public commit or test fixture contains a private tracker key or URL.

Good: the code describes the behavior; the private tracker records the commit.

Bad: an agent working in a public repository receives a private issue body and
copies its acceptance criteria into the pull request.

Good: the agent receives a public-safe summary, and the private issue keeps the
rest.

Good: a private repository links a private issue when both have the same
readers.

Bad: a private repository with five collaborators links a document shared with
one person; the other four learn that it exists.

## If a reference is already public

Stop and tell the user. Do not silently edit the artifact and report it as
fixed: the text may remain in forks, clones, notifications, and indexes.
History rewriting, force-pushing, and cache or fork purges are the user's
decision.

## Secrets

Never include secrets, credentials, tokens, private keys, or personal data in
any artifact, public or private. A private artifact can be shared or exposed
later.
