# Configuration

## Weekly workflow

`.github/workflows/ralphy-weekly.yaml` starts by hand only. Its jobs:

| Job | Holds | Does |
| --- | --- | --- |
| `agent` | the API key, read access | writes a PRD from the public research notes, runs the loop on a copy of the template, packs a patch |
| `propose` | the write token | judges the patch with the template's scripts, adds it as `upstream/<run id>.patch` and opens a PR |
| `drill` | nothing | by hand, in place of `agent`: leaves a fixed blocked note, see [Blocked runs](#blocked-runs) |

The PR holds one file that nothing here runs or applies. `agent` and `propose` use the template at
the commit of the `ralph` submodule. The design and its limits are in the template's `docs/research/agentic-ci-hardening.md`.

### Owner setup before the first run

1. Claude Console: a workspace of its own with a spend limit, and a key in it for this repository only. The limits
   in the workflow are the CLI's own estimates, so the spend limit is the hard bound.
2. Settings, Environments: create `claude-loop`.
   - Deployment branches: "Selected branches and tags", with `main` as the only entry.
   - Required reviewer: the owner. Leave "Prevent self-review" off and turn admin bypass off.
   - Environment secret `ANTHROPIC_API_KEY` with the key from step 1. Delete a repository secret of that name.
3. Settings, Actions, General: turn on "Allow GitHub Actions to create and approve pull requests". Without it the
   run leaves the branch, but no PR.
4. For blocked runs: create the label `agent-blocked`, and a repository secret `PRIVATE_NAMES` with the names that
   must never be posted, one per line. It has to be a repository secret: neither the job that calls
   the shared workflow nor the shared workflow itself uses an environment. Without the label or the secret,
   nothing is posted and `agent-blocked.yaml` fails.

Create the environment first. GitHub makes a missing one at the first run, without any protection.

### The first runs

The template's design asks for two steps, under "Before the first real run":

1. Done on 2026-12-16 in the template repository: a
   [dry run](https://github.com/qte77/ralph-loop-cc-tdd-wt-vibe-kanban-template/actions/runs/49745219656)
   of all five agent steps on a hosted runner, in the real sandbox, with a dummy key and a fake API. All its
   checks passed. It used the same agent scripts as the `ralph` commit here, with this repository's CLI
   lockfile, PRD prompt and loop instruction.
   Still untested: the real API, and in `propose` the PR text and the signed commit.
2. Then one run here, with the two iterations that the workflow has now. Compare the cost in its PR with the
   Console before another run. Raise the iterations or turn on a schedule only after that.

### Blocked runs

Nobody can answer the agent during a run. When it needs a person, `config/loop-instruction.md` tells it to write
`blocked-note.md` in the root of its checkout. When the run ends, `.github/workflows/agent-blocked.yaml`
copies the note and calls the shared workflow
[agent-blocked-issue.yml](https://github.com/qte77/.github#agent-blocked-issue), which scans the note for private
names and opens the issue `Agent blocked: ralphy-weekly`, or comments on the open one.

- That is a workflow of its own because it needs the secret `PRIVATE_NAMES`. The file whose job runs agent-written
  code must not name that secret: GitHub's docs don't rule out that the job could then read it.
- All blockers of this loop share that one issue until it is closed.
- The note is unverified agent output. Its artifact is public for one day, even when the scan stops the post.
  After that day a re-run of `agent-blocked.yaml` posts nothing, even when it ends green.
- The scan looks for the listed names only, not for keys.
- Only the loop can leave a note. The PRD call can only read, and a failed step without a note opens no issue.
  Neither does a run that was cancelled or hit the time limit during the `agent` job, even with a note.
- The run number in the issue is that of the `agent-blocked.yaml` run. The blocked run is the weekly run that
  ended just before it.
- To test the way from a note to an issue without an API call, start `ralphy-weekly.yaml` with the input `drill`.
  It uses the issue `Agent blocked: ralphy-weekly-drill`. It does not test whether the agent can write the note
  or whether the `agent` job finds it; only a real run shows that.

### After a run

- The PR is opened with the workflow's own token, so GitHub holds its Actions workflows until they are
  approved on the PR.
- Read the patch before anyone applies it. The PR text names the parts to read first and has the apply steps.
- The run summary has the commits of both inputs. The `ai-agents-research` input is not pinned: each run reads
  its `main`. The artifact `candidate` is kept for three days.
- A run in which no story passed can still open a PR. The PR text lists the state of each story.
- A run that fails, or in which a step hits its own time limit, opens no PR. Its patch is still in the artifact,
  unless the run ended before or in the "Prepare" step, which refuses a template commit that fails its own
  `make validate`. GitHub's docs don't say whether a step over its limit counts as failed or as cancelled. In
  the source of its runner (v2.339.0) it counts as failed.
- If the `agent` job is cancelled or hits its limit of 180 minutes, there is no PR and no artifact: the steps
  that pack and upload the patch are skipped after a cancel.

### Settings

They are in the `env:` block of the `agent` job: the cost limits, turns per call, tools and timeouts. The number
of loop iterations is the last argument of the "Run the loop" step. The prompts are `config/prd-generation-prompt.md`
and `config/loop-instruction.md`.

## Compound-learning variables

`config/compound.env` is sourced by `.scaffolds/contrib.sh`, for local work. The weekly workflow does not read
it and sets `COMPOUND_ENABLED=false`. Every value can be overridden from the environment. The defaults point at
the qte77 Codespace layout.

| Variable | Default | Meaning |
| --- | --- | --- |
| `WORKSPACE_ROOT` | `/workspaces/qte77` | Root that holds sibling repo checkouts |
| `CLAUDE_HOME` | `$HOME/.claude` | Claude Code user directory |
| `COMPOUND_ENABLED` | `true` | Turns compound learning on |
| `REPO_INDEX` | `$WORKSPACE_ROOT/qte77/registry/index.json` | Repo registry index |
| `COMPOUND_LEARNINGS_PATH` | `$WORKSPACE_ROOT/ai-agents-research/docs/learnings` | Learnings to read |
| `COMPOUND_MEMORY_PATH` | `$WORKSPACE_ROOT/ai-agents-research/triage` | Triage notes to read |
| `COMPOUND_PLANS_PATH` | `$CLAUDE_HOME/plans` | Claude Code session plans |
| `CC_PROJECTS_PATH` | `$CLAUDE_HOME/projects` | Claude Code project transcripts |
| `CC_TASKS_PATH` | `$CLAUDE_HOME/tasks` | Claude Code task files |
| `CC_TEAMS_PATH` | `$CLAUDE_HOME/teams` | Claude Code team files |
| `CC_STATS_PATH` | `$CLAUDE_HOME/stats-cache.json` | Claude Code usage stats cache |
| `COMPOUND_WRITEBACK_ENABLED` | `true` | Write learnings back after runs |
| `COMPOUND_WRITEBACK_INTERVAL` | `3` | Write back every N iterations |
| `COMPOUND_WRITEBACK_TARGET` | `$WORKSPACE_ROOT/ai-agents-research/docs/learnings` | Write-back destination |
