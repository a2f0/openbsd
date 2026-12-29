# Repository guidance

Read [README.md](README.md), [provisioning](docs/provisioning.md),
[baseline operations](docs/baseline.md), and
[dependency maintenance](docs/dependency-upgrades.md) as relevant before making
changes. Resolve GitHub identity with `gh repo view --json nameWithOwner`, work
on a feature branch, use Conventional Commits, and preserve unrelated edits.

Keep public controller entrypoints at the repository root and the deployable
native OpenBSD implementation in `baseline/`.

## Setup and validation

Put the `.mise.toml` Bun and uv versions under `~/.local/share/mise/installs`
first on `PATH` rather than running `mise trust`. Install controller tooling
with `bun install --frozen-lockfile && make deps`. These are **controller-only**
dependencies: the OpenBSD host uses base tools only and must never gain packages
or Python.

Validate locally with `bun run check` (runs `make lint syntax test test-provisioning`
with mocked effects plus `bun run agents:check`; requires Expect). `bun run check`
does not replace CI's disposable OpenBSD VM `check` job. **Never provision a VM
or apply the baseline to a real host** to validate maintenance, docs, or tooling
changes. No repository Git hooks are installed.

## Output capture

Run noisy finite commands via `bun run agent:run --label <name> -- <cmd>` and
inspect logs (including warnings) with `bun run agent:logs <log-path>`. Run
`bun run check` and reviews directly.

## Disk space

Never stop or ask on low disk or `ENOSPC`: proactively run
`bun run agent-tool space --ensure 20 --apply` before heavy builds/tests; use
`space-cleanup` if still short.

## Shared skills and shipping

After updating `@a2f0/agent-tool` or `agent-tool.json` (`skills`/`permissions`),
run `bun run agents:sync` and commit generated outputs together; never edit
managed skills or generated rules. There is no package release or deploy
workflow, and managed permissions never authorize real-host operations.
