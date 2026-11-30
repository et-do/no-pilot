# CLAUDE.md

Context for Claude Code sessions working in this repository.

## What this is

**no-pilot** is a zero-trust MCP server written in Go. It mirrors GitHub Copilot's built-in VS Code agent tools (read, search, edit, execute, web) and enforces a YAML policy on every tool call. It ships as a single binary with no cloud dependency.

## Active initiative: no-pilot as a zero-trust control plane for AI coding agents

no-pilot is being repositioned as a **vendor-neutral, zero-trust control plane for AI coding agents**. One committed policy file (`.no-pilot.yaml`, capability-based schema v2) is compiled by `no-pilot sync` into every enforcement point: the agent container, Claude Code settings, Copilot config. no-pilot adds its own fail-closed enforcement (MCP tool server, Claude hook), and verification (`doctor`, canary suite, audit log) proves it holds. It trusts **neither the model nor the AI vendor's software**:
1. **Contain:** an agent container (or Docker Sandbox) with no credentials, no Docker socket, an egress allowlist and read-only protected paths. This is the boundary.
2. **Constrain:** no-pilot policy, with the strict profile (native agent tools off, no-pilot MCP tools only) as the default.
3. **Verify:** pinned agent version, canary suite, `doctor`.

It pairs with the team's workflow (Windows + WSL + dev containers + compose) through a **sidecar** agent container next to the team's untouched dev container, but it stays generalized: additive, standard formats, pluggable adapters, every default is a setting, reversible (`remove`/`eject`/`migrate`).

- **Read [docs/plans/claude-code-support.md](docs/plans/claude-code-support.md) before starting any work.** It holds the product definition, principles (P1–P7), decisions (D1–D28), verified facts (incl. vendor CVEs and Docker Sandboxes), gaps in this codebase (G1–G16), the target design, **Phase 0 validation with gates**, the Milestone 1/2 PR plan, and the test matrix.
- The engineer-facing setup guide (draft spec of the target experience) is [docs/setup-claude.md](docs/setup-claude.md).
- Progress is tracked in [TODO.md → Claude Code support](TODO.md#claude-code-support). **Phase 0 comes before any Milestone 1 PR**, because its gates can change defaults.
- Record decisions in plan §2 and manual test results in plan §7.4.
- Don't extend the v1 per-tool `tools:` schema with new features; new capabilities go into schema v2.
- The VS Code bridge (`feat/vscode-bridge` branch) is **parked** for security reasons (plan D25). Don't merge or extend it.

## Repositories and remotes

- **Canonical repo: `et-do/no-pilot`** (git remote `upstream`). Push PR branches to `upstream` and open PRs against `et-do/no-pilot:main`. release-please runs there.
- `NoiseDigital/no-pilot` (remote `origin`) is a fork that only syncs from upstream. Don't release from it or open feature PRs against it.

## Layout

| Path | Purpose |
|---|---|
| `main.go` | Entry point. Serves MCP over stdio. No subcommands yet; `hook`/`init`/`sync`/`doctor`/`remove`/`eject`/`migrate` are planned (target layout in plan §5.1). |
| `internal/config` | Loads `.no-pilot.yaml` (project) and the user config (`os.UserConfigDir()/no-pilot/config.yaml`). Zero-trust merge. `watcher.go` hot-reloads. |
| `internal/policy` | Enforcement middleware (`Enforce`, `EnforceWithPaths`, `EnforceWithCommand`, `EnforceWithURL`), command/path/URL matching, shell-escape and hop detection, `.no-pilot.yaml` self-protection. |
| `internal/server` | Builds the MCP server and registers every tool group. |
| `internal/tools/{read,search,edit,execute,web,browser}` | One file per tool plus `register.go`. Tool names are `<group>_<camelName>` (e.g. `read_readFile`), and the name is also the policy key. |
| `internal/terminalstate` | Managed terminal sessions for the execute tools. |
| `internal/logging` | Log levels (`NO_PILOT_LOG_LEVEL`). |
| `internal/testutil` | In-process MCP client helpers for tests. |

## Commands

```sh
make test        # go test -race -count=1 ./...
make lint        # golangci-lint run ./...
make smoke       # server startup + core tools integration test
make build       # bin/no-pilot
make install     # go install + copy to /usr/local/bin (devcontainer)
GOOS=windows go vet ./...   # cheap Windows compile check from the Linux devcontainer
go test ./internal/policy -run TestName -v
```

CI ([.github/workflows/ci.yml](.github/workflows/ci.yml)) runs smoke, race tests, golangci-lint, and a cross-compile matrix. Tests only run on Linux today; the plan adds a Windows job.

## Conventions (non-negotiable)

- **Conventional Commits for commit messages and PR titles** (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`). release-please derives versions from the squash title. Never tag manually. See [CONTRIBUTING.md](CONTRIBUTING.md).
- Trunk-based: short-lived branches off `main`, one PR per logical change.
- **Fail closed.** Invalid patterns, unparseable input and config errors must deny or refuse to start, never silently allow.
- **Zero-trust merge.** Restrictions only tighten across config layers: `allowed: false` is sticky, deny lists union, and allowlists AND across layers. Any new config field must define and test its merge behaviour.
- Every tool handler goes through policy middleware. New tools must too.
- Tests sit next to the code (`*_test.go`). Policy changes need bypass-style table tests.
- Update README, TODO.md and the plan in the same PR as the behaviour change.

## Environment notes

- The usual dev environment is the devcontainer (Linux, Go 1.24). Copilot there launches the server with `go run .` via [.vscode/mcp.json](.vscode/mcp.json). Leave that file alone.
- This repo's own devcontainer is **not hardened yet**: it forwards host credentials and has full network access. Hardening it is optional work in plan PR 14; ask before changing it.
- **Windows-host behaviour (Docker Desktop/WSL2) can't be verified from inside the devcontainer.** Use Windows-style path strings in pure-function tests, `GOOS=windows go vet`, and the Windows CI job. Ask the maintainer to run anything that needs the real host.
- `.no-pilot.yaml` is gitignored in this repo because the developer keeps their own. Consumer repos commit theirs.

## Safety while building the Claude Code hook

- **Don't add a no-pilot PreToolUse hook or strict deny list to this repo's own `.claude/settings.json` or `settings.local.json`** until the plan's PR 14 says so. The hook fails closed, and strict denies remove your native tools, so either one can stop your own session.
- Run Phase 0 spikes, hooks and profile tests in scratch folders, `examples/*`, or separate containers.
- Don't edit `.no-pilot.yaml`, `.mcp.json` or `.claude/settings*.json` to weaken enforcement. These are the files the project protects from agents.
