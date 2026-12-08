---
description: Push the branch and open its pull request; with merge, wait for green CI and merge.
argument-hint: '[<target-branch>] [merge]'
---

# /mluk-repo:create-pr

One hop: the current branch into its target through a pull request. Reads
`## Repository` for `base branch`, `chain`, `protected`, `upstream`,
`validate`, `full gate`, `merge method`, `delete branch`, `pr language`,
`remote account`, `environments`, and `## Docs` for `roadmap`.

**Writes to git and GitHub**, each step on confirmation. Without `merge` it
stops after printing the PR URL.

## Arguments

- `<target-branch>` — the PR base. Default: the branch after the current one
  in `chain` (without one, asked as `${CLAUDE_PLUGIN_ROOT}/reference/profile.md`
  says).
- `merge` — after the PR is open, wait for CI and merge.

## Steps

1. **Pre-flight.**
   - `git branch --show-current`. The current branch is protected and no
     target was given → stop; protected branches advance through
     `/mluk-repo:promote`.
   - `git status --porcelain`. Dirty → show the diff and offer
     `/mluk-repo:commit` as a code block. Do not commit or stash on the
     owner's behalf.
   - `git remote -v`, `gh auth status`. The remote alias must match the
     profile's `remote account` and `gh`'s active account must own the
     repository (`github-accounts` skill); otherwise stop and say so. An
     `upstream` remote is out of scope — a PR must target `origin`.
   - **The plan's status travels with the work.** The profile's `roadmap`
     is tracked here (`git ls-files --error-unmatch <path>`) and the rows
     the merge moves do not hold their new statuses yet, whatever else the
     branch changed in it → offer its status edit as a commit before the
     push, by the roadmap's own conventions as `/mluk-repo:next` step 8
     reads them. The task's row takes the status it holds once merged — the
     roadmap's word for done, or for awaiting release where a release
     follows the merge — since the edit lands with the merge and an `in
     progress` would stay after it; it names the open PR's number when one
     exists (`gh pr list --head <branch> --state open`), else the branch. A
     row the work unblocked moves to its new status in the same edit, which
     also replaces the branch names of rows already merged with their PR
     numbers (`gh pr list --state merged --head <branch>`). The commit is made here, on its
     own yes, with the message by the `commit-conventions` skill — not
     through `/mluk-repo:commit`, which hands over to a review. Then its
     path's targeted checks, recorded `targeted` when a row covers it, by
     "The gate"; a roadmap no row covers is left to the gate below. A
     roadmap outside this repository's git waits for the merge (step 6).
   - The gate, by `${CLAUDE_PLUGIN_ROOT}/reference/commands.md`, "The
     gate": `python3 "${CLAUDE_PLUGIN_ROOT}/scripts/gate_record.py" check <tree> --base <base>`
     (`--small` for a small change) says `skip` → a line saying so;
     otherwise the full `validate` — red → stop and show; green →
     `python3 "${CLAUDE_PLUGIN_ROOT}/scripts/gate_record.py" record full <tree>`. With `full gate: ci`, no local run — the question with a reason
     that rule names, or nothing.
   - Behaviour, domain or scope changed and the docs did not → offer
     `/mluk-repo:update-docs` as a code block before pushing.

2. **Show what moves.**

   ```bash
   git fetch origin <target> --quiet
   git log --no-merges origin/<target>..HEAD --pretty=format:'%h %s'
   git diff --stat origin/<target>...HEAD
   ```

   Empty → nothing to PR; stop. Flag what the PR body must mention:
   migrations, new dependencies, new runtime config keys, anything in the
   profile's blast-radius list.

3. **Draft the texts** by the `pr-conventions` skill — read the last merged PRs
   first. Show title and body in the chat as a code block, before the
   confirmation of the push: a file path or a pointer alone is not showing
   them, and the question that follows names only the title.

4. **Push** — on confirmation, only if the local branch is ahead of
   `origin/<branch>`: `git push -u origin <branch>`.

5. **Open or reuse the PR.**

   ```bash
   gh pr list --head <branch> --base <target> --json number,url,state,title
   ```

   - None → on confirmation `gh pr create --base <target> --head <branch>
     --title "<title>" --body "$(cat <<'EOF' … EOF)"`. Verify the PR targets
     `origin`, not a fork parent; if `gh` picked the parent, stop.
   - Open → reuse; new commits attach. Regenerate title/body only on explicit
     confirmation via `gh pr edit`.
   - Closed, not merged → ask: reopen or create anew.

   Print the URL. **No `merge` → stop here.**

6. **With `merge`.**
   - Read the review ledger for this branch (profile `ledger`, see
     `/mluk-repo:review`). A pass whose head differs from the current one
     only by the roadmap (`git diff --name-only <pass head> HEAD` lists its
     path alone) counts as on the current head. No pass on the current
     head, or `major`+ findings still `open` or `disputed` → print that and
     merge only on an explicit yes. Merging without a review stays
     possible; it should not be accidental.
   - The checks, by `${CLAUDE_PLUGIN_ROOT}/reference/commands.md`, "Waiting
     for checks", or coming back later on the owner's word. Anything but
     `success` → stop and print it, with the failing checks and
     `gh run view <run-id> --log-failed` after `failed`; no retry, no bypass.
     No CI configured — no workflow under `.github/workflows` — → say so and
     state when `validate` last ran.
   - Re-confirm, then `gh pr merge <n> --<merge method>` plus
     `--delete-branch` when `delete branch` is `merge` (or `yes`, or
     missing). With `ask`, ask after the merge whether to delete the remote
     branch; with `platform`, GitHub deletes it and the command touches only
     the local branch and the worktree. Never `--squash` unless the
     profile's method is squash; never `--admin`. Verify with
     `gh pr view <n> --json state,mergedAt`.
   - `git fetch origin --prune --quiet && git checkout <target> && git pull
     --ff-only origin <target>`. A failed fast-forward is a desync for a human.
     The fetch takes no refspec: with one, `--prune` drops only matching
     refs and leaves the deleted feature branch's `origin/*` behind.
   - **A roadmap outside this repository's git** — ignored, untracked, or in
     a sibling: offer its patch now, by `/mluk-repo:next` step 8 — the
     task's row to where finished work goes (with the PR, and the release or
     "awaits release"), a row it unblocked to its new status, the source rows
     the task named to where the roadmap sends them. Applied on a yes, never
     committed. The merge is the last moment the session holds the task.
   - Offer to delete the local feature branch with `git branch -d` (safe form
     only); on "keep", return to it.
   - **The branch lives in a worktree** (`git worktree list` shows it in
     another folder): the target is checked out in the main tree, and git
     refuses to check it out a second time — so neither `git checkout <target>`
     nor `--delete-branch` (which checks it out too) works from the worktree.
     Merge without `--delete-branch`, then, from the main tree and each on
     confirmation: pull the target there (`--ff-only`), `git worktree remove
     <folder>`, `git branch -d <branch>`, and `git push origin --delete
     <branch>` — without asking under `merge`, on a yes under `ask`, never
     under `platform`. Offer this cleanup by
     default — a merged worktree left behind is clutter nobody asked for.

7. **Wrap up**: PR URL and status (`opened` / `merged` / `pending CI`), the
   `git-safety` reminder line, then run `/mluk-repo:handoff` yourself, without
   asking — after opening it names the review or the merge to run next, after
   a merge the next task. A merge into a branch with an `environments` row
   says its environment went unchecked and ends with
   `/mluk-repo:promote <target>` instead.

## Hard rules

- Confirm before each `git commit`, `git push`, `gh pr create`, `gh pr merge`.
  One yes is not a blanket.
- Never push directly to a protected branch; never touch `upstream`.
- Never `--force`, `--no-verify`, `--admin`; never a squash the profile did
  not ask for.
- PR text in the profile's `pr language` (English by default), no attribution.
