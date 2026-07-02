---
name: worktree
description: Create a new branch and an isolated git worktree for it, so development (including by other agent sessions) can happen without touching the current checkout.
disable-model-invocation: true
---

# Worktree — isolated branch + checkout

The user wants to start work on something new without disturbing their current checkout — usually so they (or another agent session) can work in it independently while other work continues elsewhere. Your job is to create a new branch and a matching `git worktree` for it, then hand back a path they can `cd` into or point a new agent session at.

## What to do

1. **Determine the task/branch name.**
   - If `$ARGUMENTS` gives one, use it (slugify: lowercase, spaces/underscores → hyphens, strip anything not `[a-z0-9-]`).
   - If `$ARGUMENTS` is empty, ask the user what they're working on before creating anything.

2. **Find the repo root and base branch.**
   - Repo root: `git rev-parse --show-toplevel`.
   - Base branch: the current branch, unless the user says otherwise. If they want to branch off the default branch instead (e.g. `main`), use `git symbolic-ref refs/remotes/origin/HEAD` (or ask) to find it.
   - Check `git status` first — if the current checkout has uncommitted changes, that's fine (they stay in the current checkout; the worktree starts clean from the base branch's tip), but mention it so the user isn't surprised those changes aren't in the new worktree.

3. **Pick the worktree path.**
   - Convention: a sibling directory next to the repo, named `<repo-name>-worktrees/<branch-slug>`. E.g. for a repo at `/Users/x/repos/foo` on branch `fix-login`, use `/Users/x/repos/foo-worktrees/fix-login`.
   - This keeps worktrees fully outside the tracked repo tree — no `.gitignore` changes needed, and nothing to accidentally commit.
   - If a worktree already exists at that path, say so and ask whether to reuse it, remove it, or pick a different name — don't silently overwrite.

4. **Create the branch and worktree in one step:**
   ```bash
   git worktree add -b <branch-slug> <worktree-path> <base-branch>
   ```
   Use the actual base branch name/ref you determined in step 2, not a hardcoded default.

5. **Confirm what happened.** Report:
   - The branch name and what it was based on.
   - The absolute worktree path.
   - A reminder that this is a fully separate checkout: commits, edits, and running processes there don't affect the original checkout, and vice versa. To hand it to another agent session, they should launch that session with the worktree path as its working directory.

## Guardrails

- Never run this inside an existing worktree without checking — creating worktrees-of-worktrees works but confuses paths; confirm with the user if `git rev-parse --show-toplevel` looks like it's already inside a worktree (`git worktree list` will show more than one entry rooted at the same `.git`).
- Don't delete or prune existing worktrees as part of this skill — that's a separate, more destructive action. If the user wants cleanup, point them to `git worktree remove <path>` and `git worktree prune`, but ask before running them.
- Don't force-create a worktree over a path that already has content unrelated to git worktrees — check first.

## The task

$ARGUMENTS
