# Phase 2: the target layout

```
AGENTS.md                     canonical project rules. In git. Any agent reads it
CLAUDE.md                     thin layer: @AGENTS.md plus Claude specifics. In git
.claude/
  README.md                   map of the directory: what is where, who runs it
  COMMANDS.md                 the index of the project's own commands and its overrides of library ones. Here, not in commands/
  project-profile.md          what the library plugins read: repository, docs, task, checks, review, sources, copy
  project-profile.local.md    this clone's overrides: a fork's trunk, local paths of siblings. Gitignored
  settings.json               shared settings: enabledPlugins, attribution, allowed MCP, hooks. In git
  settings.local.json         personal permissions, the chat language. Gitignored
  commands/                   local overrides only. Command files only — no README here
  skills/                     the source of truth for project skills. In git
    README.md                 skill index — the subdirectory is not scanned, safe here
    <name>-local/             personal skills. Gitignored by suffix
  hooks/                      PostToolUse and friends. In git
    README.md                 exit-code contract, how to add one
  hooks-local/                personal checks. Gitignored except README
.agents/
  skills/<name>               symlinks to .claude/skills/<name>. Cross-agent convention
.mcp.json.example             MCP servers with ${VAR} placeholders. In git
.mcp.json                     generated. Gitignored
.env.example                  variable template. In git
.env                          real values. Gitignored
docs/
  README.md                   documentation index plus file conventions
  local/README.md             the personal space, the only committed file inside
```

Matching `.gitignore`:

```gitignore
# agent harness: share the project surface, keep the personal part local
.claude/*
!.claude/commands/
!.claude/skills/
!.claude/settings.json
!.claude/hooks/
!.claude/hooks-local/
!.claude/README.md
!.claude/COMMANDS.md
!.claude/project-profile.md
.claude/skills/*-local/
.claude/hooks-local/*
!.claude/hooks-local/README.md
.claude/settings.local.json
.mcp.json
.env

# docs/local — personal space, except its README
docs/local/*
!docs/local/README.md
```

`.claude/*` with a whitelist keeps `project-profile.local.md` out without a line
of its own. A repository whose `.gitignore` lists exclusions one by one instead
adds `.claude/project-profile.local.md` explicitly. A directory committed only
in part is whitelisted itself before its contents are excluded: `.claude/*`
excludes `hooks-local/` as a whole, git never looks inside an excluded
directory, and `!.claude/hooks-local/README.md` alone re-includes nothing.

**Not every gate tool reads `.gitignore`.** Claude Code puts its own
worktrees — `claude -w`, a subagent's `isolation: worktree` — in
`.claude/worktrees/<name>/`, inside the repository, with another branch's
sources and build output. A tool that walks the tree past `.gitignore` checks
them too, and the gate goes red on every branch. Probed: ESLint 9 with a flat
config walks in — `globalIgnores([".claude/worktrees/**", "docs/local/**"])`;
Vitest walks in — `test.exclude: [...configDefaults.exclude,
".claude/worktrees/**", "docs/local/**"]`, since a set `exclude` replaces the
defaults; Biome reads `.gitignore` only with `vcs.enabled` and
`vcs.useIgnoreFile`. `tsc` walks into `docs/local/` — its wildcards skip
only dot directories, so `.claude/worktrees/` stays out — and takes
`"exclude": ["node_modules", "docs/local"]`. Prettier 3 (it reads
`.gitignore`) and Playwright did not walk in. Any other tool is
probed the same way: a file it would check, put in `.claude/worktrees/x/`.

`settings.json` declares where the library comes from and enables it:

```json
{
  "extraKnownMarketplaces": {
    "mluk-agent-tools": {
      "source": { "source": "github", "repo": "maximlukyanovich/agent-tools" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": { "mluk-repo@mluk-agent-tools": true },
  "attribution": { "commit": "", "pr": "" }
}
```

Without `extraKnownMarketplaces` the plugins resolve only on a machine whose
user settings already know the marketplace — a collaborator who clones the
repository gets "enabled but not installed" with nowhere to install from. So
every marketplace `enabledPlugins` names is declared, `claude-plugins-official`
included: an interactive first start adds that one on its own, a profile used
only from the CLI lacks it. Trusting the folder registers the declared
marketplaces but downloads no plugin; the project's start command installs the
missing ones at local scope — the settings already turn them on, and a
project-scope install writes into the committed `settings.json`. No marketplace
is added by hand: a declared one needs no add, and at two scopes the add does
harm — `--scope local` replaces the committed entry and drops its
`autoUpdate` and `ref`, `--scope project` rewrites the committed
`settings.json`.
GitHub is the one source for everyone, the author included: a library change
reaches a project once it lands on the library's `main` under a raised
version, and `autoUpdate` brings it up to ten minutes after an interactive
session's first message; `/reload-plugins` applies it to an open session. A
private marketplace repository needs read access for every collaborator.
A project that pins a release adds `"ref": "<tag>"` to `source`, beside
`repo`: every clone stays on that tag, and moving to the next one is a
settings change that the next session start applies — on a machine whose
user settings do not declare `mluk-agent-tools` too, since Claude Code refuses
a project source that differs from theirs.

## Two traps that cost a rewrite

**The command index goes in `.claude/COMMANDS.md`, not in `commands/`.** Claude
Code registers **every** `.md` inside `commands/` as a slash command — including
`README.md`. It lands in the command list, is paid for in every session, and
looks like a command it is not. `.claude/` itself is not scanned, so the index
moves one floor up. `COMMANDS.md` lists the project's own commands and every
override of a library command with its reason. It does not copy the library's
commands: each plugin's `help` lists them from their frontmatter, and a copy
goes stale with the next library release.

The limitation applies **only** to `commands/`. `skills/` is scanned for
subdirectories containing `SKILL.md`, and `hooks/` is not scanned at all — so
`skills/README.md` and `hooks/README.md` are harmless and stay next to what they
describe.

**Skills are real directories in `.claude/skills/`, and `.agents/skills/<name>`
are symlinks to them — that direction, not the reverse.** Claude Code does not
resolve symlinks when scanning `.claude/skills/`, and custom skills simply vanish
from the list. Always edit the files under `.claude/skills/`; create the link
once:

```bash
ln -s ../../.claude/skills/<name> .agents/skills/<name>
```

## Command names

**A project command is named `<prefix>-<verb>`** — `/my-start`, a local
`/my-commit`. A file in `.claude/commands/` named like a built-in command or a
bundled skill of Claude Code takes its place in the project, without a
warning: `review.md` answers `/review`, `code-review.md` answers
`/code-review`, and the built-in is out of reach (probed on Claude Code
2.1.316). The prefix keeps today's built-ins and tomorrow's reachable, keeps a
local override apart from the library command it overrides, and typing `/my`
lists the project's commands together. One rule for every local command, the
start command included.

The prefix is Q12's answer, kept in `.claude/COMMANDS.md` under the
`Harness:` line as `Command prefix: my`. `Command prefix: none — <reason>`
keeps bare names; then each name is checked against the built-in commands
and bundled skills listed at `https://code.claude.com/docs/en/commands` —
fetched for the check, never copied into a plugin — and a name on that list is
renamed: the project takes a prefix after all, or that command alone gets a
verb not on the list (`code-review` → `inspect`). With `none`, `<prefix>-`
drops out of every name the plugin texts give: `start.md`, `/start`. No line
at all reads as `none`.

A rename moves the file and every reference to it — `AGENTS.md`,
`.claude/COMMANDS.md`, the profile's `## Checks`, README's «Agent tooling»,
the other commands, skills and docs: `grep -rn '/<old>\b'` finds them — and the agent's memory
of the project, which lives outside the repository.

