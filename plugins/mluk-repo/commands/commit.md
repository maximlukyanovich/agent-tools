---
description: Commit the current changes — checks of the changed paths, message by the preset. Never pushes.
argument-hint: '[<worktree | branch>] [topic or short hint]'
---

# /mluk-repo:commit

Produce a clean commit (or several) by the `commit-conventions` skill, with the
parameters from the profile's `## Repository`: `validate`, `targeted checks`,
`hub files`, `full gate`, `commit preset`, `commit confirm`.

**Writes to git**, and after a round of review fixes one line of the
gitignored ledger. Never pushes — that is `/mluk-repo:create-pr` or `:promote`.

A leading folder or local branch commits the work in that worktree, by
`${CLAUDE_PLUGIN_ROOT}/reference/commands.md`; every step below runs in its
tree. The rest is an optional hint about the topic. Advice, not an order: if
the diff says otherwise, pick the topic from the diff and say so in one line.

## Steps

1. **Read the profile.** No `## Repository` → ask for the validate command and
   the preset, offer to write them into the profile, then continue.

2. **Survey the working tree**, in parallel:

   ```bash
   git status -sb
   git diff --stat
   git diff --cached --stat
   git log --oneline -10
   git log @{u}.. --oneline 2>/dev/null || true
   ```

   A clean tree → say so in one line and finish — or, called by `fix` for a
   round that changed nothing, go to step 8 for its `## Fix round` line, with
   `HEAD` as the head, and the handoff. Flag secret-looking paths
   immediately (`git-safety` skill). Read `git diff` by affected area for
   substance — not whole files.

3. **Place a fix**: load the `git-safety` skill and follow its "Amending"
   section, which the profile's `amend unpushed` switches. A change that closes findings open in
   the branch's ledger (`## Review`) is a round of review fixes, so read the
   ledger first, and test the round's findings against what `HEAD`
   introduced by that section's rule 1 — a `git blame` of each anchor, not
   the files `HEAD` touched: the round's place depends on it. Say in one
   line which commit took it.
   A pushed commit is never rewritten; the fix is a new commit.

4. **Run the checks** by `${CLAUDE_PLUGIN_ROOT}/reference/commands.md`,
   "The gate": the `targeted checks` rows of the changed paths, and the full
   `validate` only for a path no row covers or a profile without the table —
   with `full gate: ci` not even then: the pipeline runs it, said in one line.
   The full gate of the range runs once per branch, in the review or
   before the push — or in CI, by the profile's `full gate` — not here. The session already ran the same checks green after its last edit
   and the commit takes the whole diff → name that run and do not repeat it.
   A migration-shipping repository: a model change without its migration in
   the diff is an incomplete commit — stop.

   A check failed → **stop**. Print the error verbatim, commit nothing, do not
   fix it quietly inside this command.

5. **Plan the commits.** One task, one commit. A diff that holds several tasks
   is split into groups; a debatable split is shown and confirmed. Behaviour
   described in the project's docs changed but the document did not → say so
   and offer `/mluk-repo:update-docs` first, as a code block.

   **A changed fact is searched for before the commit.** When the diff changes
   something the repository states in words — a level, a command, a default,
   a port, a file's role — grep the old wording across the committed documents,
   the harness, code comments and env examples. Every copy is fixed in the same
   commit, or named to the owner as left on purpose (the `kickoff` rule on
   changed statements, applied at the moment it can still be caught).

   **A file that belongs to two groups** (a catalog, a changelog, a config with
   hunks from both tasks) is not a reason to merge the groups or to stash. Stage
   the earlier group's version of that file from a snapshot without touching the
   working tree:

   ```bash
   # write the earlier-task version of the file to a scratch path, then
   sha=$(git hash-object -w <scratch-path>)
   git update-index --add --cacheinfo 100644,$sha,<repo-path>
   ```

   Commit; the working tree still holds the full file, and the remaining hunks
   go into the next commit as usual. The scratch version must pass the same
   formatter as the tree (run it with the project's config), and the snapshot
   is deleted afterwards. `git add -p` is the interactive alternative and is not
   available to an agent.

6. **Draft the message**: load the `commit-conventions` skill and follow the
   preset. Always with a body.

7. **Show and commit.** `commit confirm: ask` (default) → print the file
   groups, the check results, the transition rows and their proof when the
   commit changes state (`kickoff`), and the message verbatim, and **wait for
   the go-ahead**. `commit confirm: auto` → print the same for visibility and
   proceed; stop only for the reasons below.

   ```bash
   git add <explicit paths>
   git commit -m "$(cat <<'EOF'
   <message>
   EOF
   )"
   ```

   More groups → repeat for the next one.

8. **Wrap up**: `git log --oneline -<N>` with the new commits on top, and a
   one-line reminder that nothing was pushed. With `full gate: local`, or no
   key, and the tree now clean, record the checks of step 4 by "The gate", with
   `python3 "${CLAUDE_PLUGIN_ROOT}/scripts/gate_record.py" record <kind> [<tree>]`:
   `full` after the full `validate`; `targeted` when every path of the
   commit had its row and no hub file was among them — after an amend the
   whole commit's paths (`git show --name-only HEAD`), after several groups
   once, with `--commits <n>`. So `review`, `create-pr` and `promote` skip a
   second run. After a round of review fixes (step 3), once the commit exists
   — a call of its own, so a refused commit leaves no line — append to the ledger
   `## Fix round — <date> — head <short sha> · fix "<subject>" · closes <ids> · left <ids>`:
   `fix` names the subject of the fix commit the round made or amended,
   `into` in its place the subject of a series commit it went into (step 3);
   a round that changed nothing has neither. `left` holds the ids the round
   took and could not close, and `left` or
   `closes` goes when it has no ids. Both come from `fix`'s report in this
   session; without one, `closes` holds the open ids whose anchors the commit
   answers, this command's reply names them, and nobody is asked. A later round that
   amends the fix commit adds its own line. No
   status changes here: that is the next review's, in its step 7. An entered
   session leaves to write the line, then enters again
   (`${CLAUDE_PLUGIN_ROOT}/reference/commands.md`). Then, after every commit, run
   `/mluk-repo:handoff` for the same worktree or branch yourself, through the
   Skill tool, without asking — in the middle of a plan it prints the next
   slice; after a task's last commit or a round of review fixes, the review
   to run next, in a fresh session, or here for a small change.

## When to stop and ask

- A check failed, or a model change has no migration.
- The diff contains unplanned changes: files outside the task, stray
  reformatting, build artefacts, an unexplained dependency edit.
- A path looks like a secret.
- The project's `## Task` names a blast-radius operation and the diff touches
  it without the effect being stated.

## Hard rules

- `git add` with an explicit path list only.
- Never `--no-verify`, never amend a pushed commit, never push.
- No agent attribution, English message, body always present.
- Do not edit sources just to make a check pass — a real failure is a
  separate, visible step.
