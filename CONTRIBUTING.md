# Contributing

Issues and pull requests are welcome — a rule that misfired in your project, a
trap worth naming, a fix.

- Plugin texts, commits and pull requests are in English (the business-Russian
  skill is the one exception: its subject is Russian).
- A rule that names your project's paths, ids or design system belongs in your
  project's profile, not here.
- No real project is named — not its name, issue keys, paths or quotes, in
  the change or in the pull request.
- A change to a plugin's files, its README aside, raises that plugin's
  `version` in `plugin.json` — the levels are in [`AGENTS.md`](AGENTS.md) §1.
  Without the raise the change reaches nobody.
- Before opening a pull request, run the checks in
  [`AGENTS.md`](AGENTS.md) §3 — `python3 scripts/check.py` after `git fetch`;
  in a fork, pass `--base upstream/main` — and run the changed command or
  skill once: in a real repository for a change of behaviour, from the
  branch in a scratch directory for a change of wording (§3 says how) — say
  in the pull request which run it was and why. To try a plugin straight
  from a checkout, without installing: `claude --plugin-dir
  <checkout>/plugins`.

The conventions — commit format, command naming, descriptions — are in
[`AGENTS.md`](AGENTS.md) §2 and the repository layout in §4; the model behind
the plugins is in [`docs/design.md`](docs/design.md).
