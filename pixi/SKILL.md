---
name: pixi
description: Use for running project commands in Pixi workspaces, managing pixi.toml, Pixi-enabled pyproject.toml or pixi.lock, and troubleshooting Pixi environments, dependencies, tasks or global tools.
---

# Pixi workspaces and tasks

## Run existing code

Use `pixi run` for project commands, including inline checks. Follow the project's
lock policy and select its environment with `-e NAME` when needed. For example,
when the project uses the existing lock without checking manifest agreement:

```bash
pixi run --frozen python -c 'import sys; print(sys.executable)'
```

Do not hard-code `.pixi/envs/...` paths: `run` activates the environment and
supports detached environments. It normally synchronizes packages as needed;
no separate install is required. Use `--manifest-path` if discovery is ambiguous.

- Normal `run` may refresh the lock. `--locked` requires manifest agreement;
  `--frozen` skips that check. Do not combine them. `--as-is` also skips
  installation and requires an already prepared environment.
- A traceback or argument error from the program is not itself a Pixi failure.
  Check the failing command and environment before changing dependencies.
- For standalone utilities, follow the user's temporary-tool policy. `pixi exec`
  creates an independent environment; it does not reuse project dependencies.

## Change a workspace

Read the manifest and project instructions first. Preserve the toolchain,
channels and platforms. Features own dependencies; environments compose features.
Use `--feature` for add/remove and `--environment` for run/install/list.
Check which environments share a feature before changing it.

Declare dependencies with `pixi add` or `pixi add --pypi`, not undeclared pip or
conda installs. Never hand-edit `pixi.lock`. Review manifest and lock diffs
together, including after a partially successful command chain.

## Workflows on demand

For routine execution the guidance above is sufficient. Read only the workflow
needed for the next decision. Resolve unfamiliar flags with the installed
subcommand's `--help`. Examples were checked with Pixi 0.71.1.

| Current goal | Read | Scope |
|---|---|---|
| Initialize or import a workspace | [initialize](<workflows/initialize.md>) | Manifest format, channels, platforms, existing Python projects |
| Add, remove, update, or upgrade packages | [dependencies](<workflows/dependencies.md>) | Conda/PyPI specs, feature ownership, lock policy |
| Compose features and environments | [environments](<workflows/environments.md>) | Default feature, isolated environments, solve groups |
| Run code or manage tasks | [run](<workflows/run.md>) | Project execution, task definitions, temporary execution |
| Inspect packages or troubleshoot | [inspect](<workflows/inspect.md>) | Diagnostics, reverse dependencies, targeted repair |
| Install or manage global CLI tools | [global](<workflows/global.md>) | Isolated global tools, exposure, update, uninstall |

See the [official reference map](<references/official-docs.md>) for local documentation snapshots and upstream links.
