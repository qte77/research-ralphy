# Paths and commands for this run

You work on the ralph-loop template itself, so these paths replace `src/` and `tests/` in the workflow above:

- Tests: BATS files in `ralph/scripts/tests/`, named `test_<topic>.bats`.
- Code: shell scripts in `ralph/scripts/`. Documents: `docs/`.
- `git add` those paths, not `src/` or `tests/`.

A later check rejects the whole run if any commit touches something else. Never change:

- `src/`, `tests/`, `docs/plans/`, `ralph/scripts/ci/`, `ralph/REQUESTS.md`
- a file or folder whose name starts with a dot
- `AGENTS.md`, `CLAUDE.md`, a `Makefile`, `package.json`, `pyproject.toml`, or a lock or requirements file

Change few files: the check also rejects more than 50 files or a patch over 256 KB.

The only commands that run are `make validate`, `make validate_quick`, `git add` and `git commit`. Type them exactly
like that, one per call, without `cd`, pipes or options before the command. Use Read to look at a file. To create a
file, use Edit with an empty `old_string`.
