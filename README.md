# Yams skills

Portable agent workflows for tilling, sowing, harvesting, and cultivating
shared project memory with [Yams](https://github.com/PonchoPig/yams).

These skills target the released Yams 0.1.0 (tag `v0.1.0`) and its published
capability contracts.

## Skills

- `yams-harvest` harvests durable project knowledge during ordinary work.
- `yams-sow` preserves one verified, durable, reusable finding.
- `yams-till` inspects, plans, and applies explicitly approved repository
  memory initialization or upgrades.
- `yams-cultivate` audits, refreshes, consolidates, and repairs an existing
  structured memory corpus.

The skills contain agent workflow only. Yams owns repository layouts,
schemas, validation, manifests, filesystem safety, and recovery.

## Install

Node.js 22.20 or newer is an installer only prerequisite. If needed, Homebrew
users can install it with `brew install node`. Node and `npx` are not Yams
runtime dependencies.

Install all four skills globally:

```sh
npx skills add PonchoPig/yams-skills --skill '*' --global
```

To share a reviewed copy of the maintenance skill with contributors, run this
inside the repository, choose **Project** at the scope prompt, and commit the
installed files:

```sh
npx skills add PonchoPig/yams-skills --skill yams-cultivate
```

The committed copy travels with `git clone` and can be customized for the
project. In Claude Code, a personal (global) skill takes precedence over a
project skill with the same name, per its
[skill precedence rules](https://code.claude.com/docs/en/skills#resolve-skills-that-share-a-name).
To use the project copy in Claude Code, remove its global copy for that harness:

```sh
npx skills remove yams-cultivate --global --agent claude-code
```

Reinstalling or updating global skills can restore that copy; repeat the removal
afterward when using the project copy in Claude Code.

Neither project nor global installations update automatically. Run
`npx skills update` to choose a scope and refresh its installed skills.
Updates can overwrite local customizations: save them before updating, then
review the resulting diff and reapply any changes you need before committing.

The `npx skills` tool asks which supported harnesses to target and owns their
links or copies plus `skills-lock.json`. This repository does not maintain a
Claude-, Codex-, Cursor-, or OpenCode-specific installer.

Installing these skills does not install Yams. Install or build Yams
separately and confirm the required contracts with:

```sh
yams-wiki capabilities --json
```

These skills require Yams 0.1.0 or newer (tag `v0.1.0`). `compatibility.json`
pins `minimum_yams` and `minimum_ref` to that release, verified by both
compatibility lanes.

## Development

```sh
python3 -m unittest discover -v
./scripts/test-skills.sh
./scripts/test-yams-contract.sh /path/to/yams-wiki
```

The installer test uses a temporary HOME and project. It never installs into a
developer's real harness directories.

## License

Licensed under either Apache-2.0 or MIT, at your option.
