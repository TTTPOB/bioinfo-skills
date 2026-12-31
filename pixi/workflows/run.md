# Run commands and manage tasks

## Execute in the workspace

Read the manifest's tasks and environment composition. Select an existing
suitable environment and prefer a defined task when it matches the requested work.

```bash
pixi task list
pixi task list --environment analysis
pixi run -e analysis python script.py
pixi run -e analysis test
```

These examples assume the environment and task exist. Use `--manifest-path`
when running from a directory where manifest discovery could be ambiguous:

```bash
pixi run --manifest-path /path/to/pixi.toml -e analysis python script.py
```

Run activates and synchronizes the environment as needed. Add `--locked` when
execution must require a matching lock. For an already-installed environment,
`--as-is` means `--no-install --frozen`; it will not repair a missing installation.

If a task shadows an executable, use `--executable`:

```bash
pixi run -e analysis --executable python -c 'print("hello")'
```

## Define repeatable tasks

```bash
pixi task add test 'pytest tests/' --feature test --default-environment test
pixi task add lint 'ruff check .' --feature lint --default-environment lint
pixi task add analyze 'python analyze.py' --cwd scripts
pixi task add report 'python report.py' --depends-on analyze --cwd scripts
```

Task commands execute from the workspace root by default. A task's `cwd` is
relative to that root. Check that referenced tasks, features, environments,
executables, and directories exist.

For direct manifest edits:

```toml
[tasks]
analyze = { cmd = "python analyze.py", cwd = "scripts" }
report = { cmd = "python report.py", depends-on = ["analyze"], cwd = "scripts" }

[feature.test.tasks]
test = { cmd = "pytest tests/", default-environment = "test" }
```

Pixi uses a cross-platform task shell, not all of Bash. For shell-specific syntax,
invoke the required shell explicitly. Read the task reference when using argument
templates, input/output caching, or dependencies with their own environment selectors.
`--skip-deps` skips declared task dependencies; use it only when that is intended.
`pixi run --dry-run` previews commands, but should not be treated as a guarantee
that environment preparation cannot happen.

## Choose run, exec, or shell

| Need | Use |
|---|---|
| Workspace packages, scripts, or tasks | `pixi run` |
| A one-off tool in a separate temporary environment | `pixi exec` |
| A persistent interactive terminal for a human | `pixi shell` |
| Activation code for shell integration | `pixi shell-hook` |

```bash
# Temporary tool; does not use the workspace's dependencies or lock
pixi exec --spec ruff -- ruff check .

# Temporary multi-package setup: repeat --spec for each package
pixi exec --spec 'python=3.12' --spec numpy -- python -c 'import numpy; print(numpy.__version__)'
```

For agent automation, use run rather than keeping an interactive shell open.
Exec has no project `--environment` selector in 0.71.1.

## Examples

Names beginning with `example-` or `example_` are fictional placeholders for
packages, features, environments, and paths. Replace them with the actual names
after reading the workspace manifest.

### Run existing project code directly

**User:** “Run the tests in the existing example-analysis environment.”

**Response:** “I'll use the project environment directly; run prepares it when
needed, so a separate install step is normally unnecessary.”

```bash
pixi run -e example-analysis python -m unittest discover -s tests -p 'test_*.py' -v
```

**Why:** Run accepts executables as well as tasks. Quote the test pattern so the
outer shell does not expand it. Use an explicit install when installation itself
is the step being checked.

### Select an isolated workspace explicitly

**User:** “Run the comparison in the existing temporary workspace without changing
the main project's dependencies.”

**Response:** “I'll select its manifest explicitly and check its interpreter.”

```bash
pixi run --manifest-path temp/example-comparison/pixi.toml python -c 'import sys; print(sys.executable)'
```

**Why:** Explicit manifest selection scopes the command to the intended workspace.
Use the reported interpreter path, including when environments are detached.
Normal run can update that selected workspace's lock and installation.

### Preserve a lock or require agreement with the manifest

**User:** “Run validation using the existing lock without refreshing it.”

**Response:** “I'll use frozen to preserve that lock. Use locked instead if you
also require it to match the manifest.”

```bash
pixi run --frozen -e example-analysis python scripts/example_validate.py
```

**Why:** Locked checks manifest/lock agreement; frozen uses the existing lock
without that check. Either can still install packages when the selected
environment needs them.

### Use exec intentionally for a one-off dependency

**User:** “Run this one-off helper with example-helper-package without adding it
to the project.”

**Response:** “I'll use a separate temporary environment with Python and the
helper's dependency.”

```bash
pixi exec --spec python --spec example-helper-package -- python scripts/example_helper.py
```

**Why:** Exec supplies temporary dependencies independently of the project lock.
For maintained project code, declare the dependency in a feature and use run.
Diagnose exceptions raised by the helper as application errors.

## Command help

| Decision | Help command |
|---|---|
| Run project code | `pixi run --help` |
| Define a task | `pixi task add --help` |
| Run a one-off tool | `pixi exec --help` |

## References

- CLI options: `pixi run --help`, `pixi exec --help`, `pixi task add --help`, `pixi task list --help`
- [Task behavior and examples](<../references/official/tasks.md>)
- [Activation and environment structure](<../references/official/environment.md>)
