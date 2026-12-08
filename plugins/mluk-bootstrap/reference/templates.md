# Templates

Skeletons only. Every example inside a skill or command is written for **this**
project's domain — carrying someone else's examples over is an anti-pattern.

## AGENTS.md

Seven sections, in this order. Anything a linter already enforces is marked
`[lint]` and not explained twice. Anything the library already states (commit
format, PR shape, git safety, the kickoff method) is a one-line pointer to the
plugin skill, not a restatement.

```markdown
# Agent instructions

## 1. Project        what it is, which surfaces, sibling repositories, current phase
## 2. Commands       install, dev, the stack — commands run from the root, how not who; the gate, tests, build
## 3. Architecture   layers table: path, responsibility, what it may import
## 4. Conventions    languages, branches, commits (preset name → skill), styling, copy
## 5. Sources of truth   priority order, design source, what to do on conflict
## 6. Working agreements  the rules that are not machine-checkable
## 7. Agent tooling   enabled plugins, local overrides, project skills, checks, hooks
```

Rules that keep it cheap: no rule appears twice; anything expressible as lint
configuration is a one-line reference, not a paragraph; the absence of a layer
is recorded deliberately, with its reason.

§6 carries one line for the efficiency journal: a remark from the developer
about the agent's speed, cost or quality of work goes as a row into
`docs/local/efficiency-remarks.md` in the same session — date, task, the
quote, context, a link, no judgement; `/mluk-bootstrap:audit` reads it.

§6 also carries a habit: a prompt or command the agent recommends to continue
the work, in any message, goes in a code block of its own, ready to copy; there
may be several. A block names a step that can run now: a step that waits on an
earlier one shows the earlier step's block first. The line above it says where
it runs, the words for a fresh session in bold. A block for a worktree runs in
a session opened in the main repository, so it is never `cd <tree> && claude`:
a prompt enters the tree by its absolute path with `EnterWorktree`, leaves with
`ExitWorktree`, `keep`, before writing to the main tree, and enters again. The
habit is a format of output, not a duty to end on a block, and it stays here
rather than in a skill: it applies to any message, and a skill loads only for
its own topic.

§6 carries one more habit: a question about a decision — "is it worth…",
"is that right?", "wouldn't … be better" — is a question, not an instruction
to do the opposite. The agent answers on the merits: a decision that holds
stays, with its reason; it changes only when the developer asks or the
argument shows it wrong. It stays here for the same reason: a skill would
load only once the agent had recognised the question, and that is what fails.

Where the formatter formats Markdown, a wide table of the harness — the
commands, §3's layers, the profile's `targeted checks` — has
`<!-- prettier-ignore -->` on the line above it. Prettier aligns a table as a
whole, so one changed cell rewrites every row and the diff hides the change
(observed: one row, 13 changed lines); under the comment the table stays as
written, and the rest of the file is formatted as before. §4 names the rule
next to the formatter.

With pnpm 11, §2 says next to how a dependency is added that one with a build
script — direct or transitive — needs an `allowBuilds` entry in
`pnpm-workspace.yaml`. A missing entry fails `pnpm add`, and every install of a
dependency the tree has not built, with `ERR_PNPM_IGNORED_BUILDS`, warm tree or
clean. A dependency the tree has already built fails one install and passes when
it is repeated, so a warm tree proves nothing: past `pnpm add`, a clean install
shows the gap — in CI on a pull request, else the deploy. The file's header gives each entry its
reason; a project with no such CI has it say to prove a new dependency with
`pnpm install --frozen-lockfile` in a fresh clone.

## CLAUDE.md

```markdown
@AGENTS.md

# CLAUDE.md

Project rules live in AGENTS.md, imported above. This file holds only what is
specific to Claude Code and written nowhere else — deleting it must not lose a
single project rule.
```

## SKILL.md

```markdown
---
name: <name>
description: <what it covers, and when it applies — the sentence that decides loading>
---

# <name>

## When it applies
## How to do it
## How not to do it
## How it is verified
```

The `description` is the whole loading mechanism. Vague means either never
loaded or always loaded.

## A local command (override)

Written only when the procedure differs from the library command of the same
job. The first paragraph names the library command it overrides and the reason.

```markdown
---
description: <one line, shown in slash-command completion>
argument-hint: '[<arg>]'
---

# /<name>

Overrides `/mluk-repo:<name>` because <the procedural difference>.

## Steps
## Hard rules      what this command must never do
```

Read-only unless stated otherwise. No implicit push, merge or PR creation;
permission applies to the current turn only.

**Arguments count from zero.** `$0` is the first, `$1` the second, and a
position no argument fills stays in the text as written. A free-text
argument — a name of several words, a query — is `$ARGUMENTS`: unquoted, its
words split into positions. A placeholder is filled inside code too, so a
command's text names one only to read it.

## .claude/COMMANDS.md

```markdown
# Commands

The library plugins enabled in [`settings.json`](settings.json) bring their own
commands; each plugin's `help` lists them (`/mluk-repo:help` first). They read
[`project-profile.md`](project-profile.md) plus this clone's gitignored
`project-profile.local.md`. This file lists only what the library does not
know: the project's own commands and its overrides.

Harness: mluk-bootstrap <MAJOR.MINOR> — <setup | audit> of <YYYY-MM-DD>.
Command prefix: <prefix> — or `none — <reason>`.

## Local

| Command | Mutating | What it does |
| --- | --- | --- |
| [`/<prefix>-start`](commands/<prefix>-start.md) | installs plugins, on a yes | First command in a fresh clone: installs the declared plugins that are missing, then runs `/mluk-repo:start` |
| [`/<local>`](commands/<local>.md) | … | … |

The start command is local because a plugin that is not installed has no commands, so
the library cannot install itself.

## Overrides

None. A local command overrides a library one only when the procedure differs
— a parameter goes to the profile. Each override is a row here:
`/<local>` overrides `/mluk-repo:<name>` because <reason>.
```

The `Harness:` line is the `mluk-bootstrap` version whose templates and
checklist the harness last matched — `MAJOR.MINOR` from
`${CLAUDE_PLUGIN_ROOT}/.claude-plugin/plugin.json`, since a patch changes no
check. `setup` writes it, `audit` rewrites it as its last change, and
`/mluk-repo:start` shows a `⚠` with `/mluk-bootstrap:audit` when the
installed plugin is ahead of it.

## The project's start command

Copied, not written: `${CLAUDE_PLUGIN_ROOT}/templates/start/` — setup step 4
says how. Its version line is what `audit` compares; a project that changes the
copy records why in `.claude/COMMANDS.md`.

## README — Agent tooling

```markdown
## Agent tooling

Optional, for Claude Code: start it at the repository root and trust the
folder. That registers the plugin marketplaces `.claude/settings.json`
declares but downloads no plugin — run `/<prefix>-start`, which installs the missing
ones and then gives the overview. A session that is already open loads new or
updated plugins after `/reload-plugins`. Other agents read
[AGENTS.md](AGENTS.md).
```

## .mcp.json.example

Servers with `${VAR}` placeholders, committed. A generator script substitutes
values from `.env` and fails loudly on a missing one — a partially substituted
config is worse than none.

## Hook contract

A `PostToolUse` hook receives the tool call, exits **0 and silent** when the
file is outside its area, and prints an actionable message otherwise. Every hook
has a test. A hook that fires on ordinary edits gets ignored and then removed.

## docs/local/README.md

The only committed file in the personal space. It states what lives there —
plans, handoffs, excerpts, a copy journal, the efficiency journal, task notes
— and one rule for the agent: this material is context, never a source of
truth, and is never quoted into committed content.

## docs/local/efficiency-remarks.md

The developer's remarks about how the agent spends time, tokens and care —
raw material for `/mluk-bootstrap:audit`, not decisions. Gitignored with the
rest of `docs/local/`, written in the conversation's language:

```markdown
# Efficiency remarks

One row per remark about the agent's speed, cost or quality of work, in the
session it was made: the words as said and what happened. No judgement — the
audit draws the conclusions and fills the last column.

| Date | Task / phase | Quote | Context | Details | Analysed |
| --- | --- | --- | --- | --- | --- |
```
