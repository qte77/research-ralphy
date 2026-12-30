# Changelog

All notable changes to this project are documented in this file.

The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Security

- `ralphy-weekly.yaml` is split into two jobs. The job that runs agent-written code holds the API key, in the `claude-loop` environment, and has no write access. The job with the write token judges the agent's patch with the template's scripts and runs nothing that the agent made. `bypassPermissions`, the piped install script and `git submodule update --remote` are gone; the Claude Code CLI and bats come from a lockfile (Refs #24).
- `actions/checkout` in `ralphy-weekly.yaml` pinned to a full commit SHA (`@v7` → `3d3c42e5aac5ba805825da76410c181273ba90b1`), matching the repository's Actions policy requiring full-length SHA pins.

### Fixed

- `config/compound.env` paths can be overridden from the environment (`WORKSPACE_ROOT`, `CLAUDE_HOME` and each variable), instead of hard-coded Codespace paths that do not exist on Actions runners; `docs/configuration.md` documents them and the workflow secrets (#21).
- `ralph_run` and `ralph_init_loop` now run inside the `ralph/` submodule (`make -C ralph`), since the included `ralph/Makefile`'s recipes use paths relative to the template's own root, and that root is one level deeper here (`ralph/ralph/scripts/...`) than at the superrepo root; same fix in `config/prd-generation-prompt.md`, which now points `generate_prd_json.py` at the double-nested script with `../docs/PRD.md` so it reads this repo's PRD, not the submodule's own (#24).
- `.scaffolds/contrib.sh`'s `adapter_validate` no longer ends in `|| true`: it now fails when the target repo's `make validate`/`make test` fails, and errors clearly when neither target exists, instead of silently passing. Added `.scaffolds/contrib.test.sh` (RED-GREEN, no CI wiring yet). The template's own `make validate` always exiting 0 ([template#90](https://github.com/qte77/ralph-loop-cc-tdd-wt-vibe-kanban-template/issues/90)) is a separate upstream issue, not fixed here (#24).
- `config/prd-generation-prompt.md`'s Selection step named a vague "contrib repos" target instead of the ralph-loop template, which `docs/UserStory.md` and [template#32](https://github.com/qte77/ralph-loop-cc-tdd-wt-vibe-kanban-template/issues/32) name as the only target (#24).

### Added

- `ralphy-weekly.yaml`: the agent can leave a `blocked-note.md`. The new `agent-blocked.yaml` then opens or updates one `agent-blocked` issue through the shared workflow in `qte77/.github`. The input `drill` tests the way from a note to an issue without an agent. It needs the label `agent-blocked` and the secret `PRIVATE_NAMES`, see `docs/configuration.md` (Refs qte77/qte77#218).
- `config/loop-instruction.md`: the paths and commands that the loop may use when it works on the template.
- `.github/dependabot.yml` entries for the `ralph` submodule (monthly) and for the CLI lockfile (weekly).
- `CHANGELOG.md` in Keep a Changelog format (#25).
- `.github/dependabot.yml` `github-actions` entry (monthly), grouping security updates together and version updates (major versions included).

### Changed

- The `ralph` submodule moves from `0155bd05` to `0352bf66` (three commits). The scripts that the weekly
  workflow calls are unchanged. New in the template: the hosted dry run and its record, and `AGENTS.md`
  as the only agent instruction file there.
- `AGENTS.md` is the only agent instruction file: the `CLAUDE.md` link to it is removed. Claude Code
  loads `AGENTS.md` by itself from 2.1.277 on, and from 2.1.281 on in sessions with telemetry off
- A run opens a PR with one file, `upstream/<run id>.patch`, which nothing in this repo applies. `docs/configuration.md` has the owner setup that the first run needs.
- `config/prd-generation-prompt.md` uses only files that the workflow checks out, names the allowed paths and states the PRD format. The two cc-meta skills are gone, because a runner has no session data for them.
- `ralphy-weekly.yaml`: the weekly `schedule` trigger is commented out until the workflow secrets exist; `workflow_dispatch` stays (Refs #24).
- Claude Code `.claude/settings.json` sets `BASH_MAX_OUTPUT_LENGTH` to `15000` and
  `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` to `50` ([docs](https://code.claude.com/docs/en/env-vars))
- `AGENTS.md` asks for a CHANGELOG entry on non-trivial changes (#25).
- README states the ralph-loop template self-improvement intent and
  current status; intent detail moves to `docs/UserStory.md` (#23).
- README rewritten to the estate doc-structure canon (#22).

### Removed

- `make ralphy_generate_prd` and `make ralphy_evolve`, which ran `claude` with `bypassPermissions`. `gh workflow run ralphy-weekly.yaml` replaces them.
