---
trigger: always_on
---

# Git Hygiene at Plan and Work Start

## When this rule applies

When starting planning or implementation work in a Git repository. Planning
includes read-only exploration; implementation includes code changes, commits,
PR creation, and merging a pull request.

Do NOT run this for standalone questions that neither produce a plan nor change
the repository. Reviewing or responding to an existing branch or PR is out of
scope; use that checkout as the workflow requires.

## Rule

Do not switch or pull an existing checkout except as provided in step 4.
Refresh the remote default branch and base new work on
`<target-remote>/<default-branch>`. The local `<default-branch>` may stay
behind; that is intentional.

`<target-remote>` is the remote receiving the change (usually `origin`);
`<target-repo>` is its `owner/name`. Without a remote, use
the local `<default-branch>` wherever `<target-remote>/<default-branch>` appears
and skip remote and `gh` operations. Planning runs steps 1-4; implementation
runs all steps, with 5-7 preparing and cleaning up the branch.

1. **Identify the default branch.** Usually `main`; when uncertain run
   `git symbolic-ref refs/remotes/<target-remote>/HEAD` and
   `gh repo view <target-repo> --json defaultBranchRef -q .defaultBranchRef.name`.
   Without a remote, use the configured default
   (`git config --get init.defaultBranch`), asking the user when uncertain.
2. **Refresh the remote default branch** with
   `git fetch <target-remote> <default-branch>` and
   `git remote prune <target-remote>`. Do not run `git switch` or `git pull`
   here.
3. **Remove stale worktrees** before creating one: `git worktree prune`, then
   `git worktree list --porcelain`.
   - If another session may be using a worktree, do not remove or reuse it;
     report and ask.
   - Remove a non-main worktree when its branch is deletable under step 6 and
     the worktree is clean, with `git worktree remove <path>`. For a
     stack-tracked branch use `gh stack sync --prune` instead.
   - An `investigate-*` worktree is removable when clean and either its plan is
     approved with the topic worktree existing, or the investigation is
     abandoned. If unsure, leave it and report.
   - A detached-HEAD worktree other than `investigate-*` is removable when its
     commit is reachable from `<target-remote>/<default-branch>` and it is
     clean.
   - NEVER use `git worktree remove --force`; keep a dirty worktree and report.
   - When its branch is also deleted, remove the worktree FIRST: a branch
     checked out anywhere cannot be deleted.
   - NEVER remove the main worktree, a worktree with uncommitted or untracked
     changes, or one whose merge status is unconfirmed. Report and leave them.
   - The session's working directory is removable once the session has moved
     outside it; see "After a Merge" step 4 for the order.
4. **Create the workspace** from `<target-remote>/<default-branch>`.
   - **Implementation**: reuse the current topic worktree, or create or reuse
     `~/.worktrees/<repo>/<topic-branch>`, where `<repo>` is the main
     worktree's basename: `mkdir -p ~/.worktrees/<repo>` then
     `git worktree add ~/.worktrees/<repo>/<topic-branch> -b <topic-branch> <target-remote>/<default-branch>`.
     If checked out elsewhere, reuse it or ask; ask before reusing a worktree
     another session may use. If the local branch exists without a worktree,
     create one and ask about a rebase when behind. For a stack, create only
     the bottom layer; the `pull-request` skill adds upper layers with
     `gh stack add`.
   - **Planning**: create or reuse a detached
     `~/.worktrees/<repo>/investigate-<slug>` with
     `git worktree add --detach ~/.worktrees/<repo>/investigate-<slug> <target-remote>/<default-branch>`
     after `mkdir -p ~/.worktrees/<repo>`. If it is clean, reset it to the
     refreshed ref before reading; if dirty, do not reset and ask. Explore and
     read files there; do not modify tracked files. Move the session outside
     before removing it.
   - **User override**: if asked to work in the current checkout, do not switch
     or pull during preparation; investigate in a temporary detached worktree.
     Before implementing, confirm with the user that the checkout is clean and
     unused, and check `git worktree list --porcelain`. For a new branch use
     `git switch -c <topic-branch> <target-remote>/<default-branch>`; for an
     existing one `git switch <topic-branch>`, asking about a rebase when it is
     behind. This is the only permitted switch.
   - New worktrees MUST go under `~/.worktrees/`. Never place symlinks inside
     a worktree: permission checks match lexical paths.
5. **Base a standalone PR on the remote-tracking default ref**: use
   `<target-remote>/<default-branch>` as `<base>` for `git log <base>..HEAD`,
   `git diff <base>...HEAD`, and `git merge-base <base> HEAD`. Never use a
   possibly stale local `<default-branch>`. For a stack, use the layer below and
   refresh it before comparing.
6. **Delete merged local branches** after their worktrees are removed; skip and
   report a branch still checked out in a kept, dirty worktree.
   - `git branch --merged <target-remote>/<default-branch>` lists regular and
     fast-forward merges; delete with `git branch -d`. If it refuses with
     `not fully merged` while HEAD is a topic branch but the branch was listed,
     retry with `git branch -D`.
   - Squash and rebase merges are invisible to that check. Confirm with
     `gh pr list --repo <target-repo> --state merged --json headRefName --limit 200`
     and delete branches matching a merged PR's head branch. Keep and report a
     branch whose name matches several PRs or whose commits are not covered by
     any merged PR. Such branches need `git branch -D`.
   - Clean branches in a tracked `gh stack` chain with `gh stack sync --prune`,
     never `git branch -D`.
   - NEVER delete the default branch, the current branch, or a branch whose
     merge status is unconfirmed. Report the last.
   - Non-GitHub repositories have no `gh`: skip squash detection and rely on
     `git branch --merged <target-remote>/<default-branch>` only, conservatively.
7. **Delete local branches only.** Do not delete the branch on
   `<target-remote>`; leave that to the host's policy (for example GitHub's
   "automatically delete head branches" setting). `git remote prune
   <target-remote>` only removes local `refs/remotes/<target-remote>/*` refs
   whose branch no longer exists on the remote: the ref shown as
   `<target-remote>/<branch>` is a local cache of the remote, not the remote
   branch itself, and a branch still on the remote reappears on the next
   fetch.

## After a Merge

Merge a pull request only when the user asks. Once the merge succeeds, bring
the local repository up to date; this section is the one place where pulling is
expected, unlike step 2.

1. Confirm the merge with `gh pr view <number> --json state,mergeCommit`, then
   run `git fetch <target-remote> --prune`.
2. Fast-forward the main worktree's default branch with
   `git -C <main-worktree> merge --ff-only <target-remote>/<default-branch>`.
   When that worktree is not on the default branch, is dirty, or cannot
   fast-forward, leave it untouched and report why; never force, reset, or
   stash.
3. Remove the merged topic worktree and delete its local branch per steps 3
   and 6. For a stack, run `gh stack sync --prune`.
4. When the merged worktree is the session's working directory, move the
   session to the main worktree first (OpenCode: `tools.opencode.session.move`
   with `directory` set to the main worktree), confirm with `pwd`, then remove
   the worktree and delete its branch. The move takes effect at the next safe
   boundary, so do not run the removal in the same call. When the harness has
   no session move, ask the user to reopen the session in the main worktree
   and continue there.
5. Report what was updated, what was left untouched, and why.
