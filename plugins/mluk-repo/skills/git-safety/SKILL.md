---
name: git-safety
description: What an agent never runs in git and gh, what needs an explicit go-ahead (commit, push, PR, merge), when to amend, staging and secrets. Use before any git or gh action that changes state.
license: MIT
metadata:
  author: Maxim Lukyanovich
  source: https://github.com/maximlukyanovich/agent-tools
---

# git-safety

Permission applies to the current turn. A yes given for one action does not
cover the next one.

## Needs an explicit go-ahead, every time

- `git commit` — unless the profile sets `commit confirm: auto`, in which case
  invoking the commit command is the authorisation and the draft is shown for
  visibility, not approval.
- `git push` — always, even after a commit was approved. "Commit" does not mean
  "push".
- `gh pr create`, `gh pr merge`, `gh pr edit` of someone else's text,
  `gh repo create`.
- Deleting a branch — safe form only (`git branch -d`), feature branches only,
  after a successful merge.

## Never

- `git push --force` / `--force-with-lease` to a shared branch.
- `--no-verify`, `--no-gpg-sign`, or anything that bypasses a hook or branch
  protection. A broken hook is fixed, not skipped.
- `git add -A`, `git add .`, `git add -u`. Paths are listed explicitly so the
  owner sees in chat what is staged.
- Direct pushes to the branches the profile's `protected` names. They
  advance only through a merged PR.
- Squash or rebase merges unless the profile says so. History is preserved
  with a merge commit.
- Pushing to, or opening a PR against, a repository named as `upstream` in the
  profile. Syncing with upstream is manual and human-only.
- `git branch -D`, `git checkout -- <file>` on the owner's uncommitted work,
  `git stash drop`, `git reset --hard` — discarding is never the agent's call.
- Committing or staging secrets: `.env`, `.env.*`, `*.pem`, `*.key`, `id_rsa*`,
  `docs/local/**`, anything with a token in it. A suspicious path is shown and
  left unstaged.

## Amending

This section holds while the profile's `amend unpushed` is `yes`, the
default. With `no`, every fix and every review round is a new commit.

**A fix to a commit not yet pushed goes into that commit** — a bug found
while the work goes on, a file that should have been in it, a wrong word in
the message. A branch merges with its history, and "fix", then "fix the fix"
tells a later reader nothing the corrected commit does not.

**A round of review fixes goes by the last commit**, not by how many
commits the branch has:

1. Every finding of the round is `HEAD`'s and no remote holds `HEAD` →
   amended into `HEAD`, whatever files the fix edits. A finding is `HEAD`'s
   when `HEAD` wrote its anchor's lines (`git blame -s -L <line>,<line> HEAD
   -- <file>` names it), or when it is what `HEAD`'s change left out — a test
   for its behaviour, a copy of a fact it changed. The files `HEAD` touched
   do not decide: they hold older commits' lines too. On a branch of one
   unpushed commit that is every round.
2. Otherwise a fix commit an earlier round added, while no remote holds it,
   takes the round — amended, or folded with `--fixup` when it is not
   `HEAD`.
3. Otherwise the round is a new fix commit on top of the series, and later
   rounds go into it.

A round that fixes `HEAD` and an older commit at once is one fix commit, not
split. The series' older commits are not rewritten for a review fix:
spreading a round across them means blame by hunk, several reworded
messages and a rebase that stops on files more than one commit changed. The
fix commit is the one an earlier round added on top of the series: the
commit whose subject a ledger's `Fix round` line names after `fix` — the
line's fields are `commit`'s, step 8. An amend or a fold changes its sha,
not its subject, so a later round keeps the subject; a fold keeps the whole
message, since git drops a fixup's own. No `fix` line means no fix commit
yet, and rule 3 makes one; a `fix` subject no commit of the branch carries
→ ask.
The review's story is in its ledger, which reads a rewritten head as `git diff <last head> HEAD`.

- Check that no remote holds it: `git branch -r --contains <sha>` prints
  nothing (for `HEAD`, `git log @{u}..` lists it).
- `HEAD` → `git commit --amend`. An older commit →
  `git commit --fixup=<sha>`, then `git rebase --autosquash <sha>~`. Before
  git 2.44 a rebase without `-i` ignores `--autosquash` and says nothing;
  there it is `GIT_SEQUENCE_EDITOR=true git rebase -i --autosquash <sha>~`.
- A rebase that stops on a conflict — a later commit changed the same lines —
  is aborted (`git rebase --abort`) and the fix becomes a new commit: a
  conflict resolved inside history the checks never see again breaks a commit.
- Reword the message when the fix changes what it says, and say in one line
  which commit took the fix. Never fold silently. The body is rewritten for
  the commit as it now stands, not extended by a bullet per round: an
  earlier round's bullet can contradict the text a later round changed.
- A pushed commit is never rewritten: the fix is a new commit, and there is no
  force push.

## Working tree

- A dirty tree before a switch, sync or promote is shown, and the owner is
  offered a commit or a stash. Nothing is stashed or discarded on their behalf.
- Splitting a mixed tree into several commits happens in the index, never by
  editing the owner's files back and forth: a file shared by two tasks is staged
  from a snapshot (`git hash-object -w` + `git update-index --cacheinfo`, see
  `/mluk-repo:commit` step 5). A pre-commit hook that rewrites staged files
  (lint-staged) restores the unstaged part on its own — check `git status`
  after the commit, before the next group.
- Conflicts during a merge stop the command; the owner resolves them, or the
  agent resolves them only with the owner's decision per hunk.

## Wrap-up

Every mutating command ends with what it did (`git log --oneline -N`, PR
URLs) and a one-line reminder of what it did not do — nothing was pushed,
nothing was force-pushed, no hook was bypassed.

A commit made outside `/mluk-repo:commit` — in the working session, by a
git call — ends the way that command does: after every commit, run
`/mluk-repo:handoff` for the same worktree or branch through the Skill tool,
without asking, rather than end on a summary.
