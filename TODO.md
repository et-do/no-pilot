# no-pilot — tool implementation tracker

Each tool mirrors a GitHub Copilot built-in agent tool and enforces the
`deny_patterns` / `allowed` policy from the merged user+project config before
executing. Tools are grouped by the same toolsets Copilot uses.

---

## Claude Code support

no-pilot is becoming a **vendor-neutral, zero-trust control plane for AI coding agents**: one policy (`.no-pilot.yaml` v2) → `no-pilot sync` → agent container + Claude/Copilot config, plus its own fail-closed enforcement and verification.
Full plan (decisions, specs, gates, success criteria): [docs/plans/claude-code-support.md](docs/plans/claude-code-support.md) · Setup guide draft: [docs/setup-claude.md](docs/setup-claude.md).
Each PR branches off `main`, is pushed to `upstream` (**et-do/no-pilot**, canonical), and has a Conventional Commit title.

### Phase 0: validate before building (plan §6.1)

- [ ] **PR 0** `docs: add zero-trust agent control plane plan` — plan, setup guide draft, CLAUDE.md, this section, `.gitignore`
- [ ] **Desk research R1–R8** — prior art; Docker Sandboxes; Copilot built-in tool controls + `.copilotignore`; dev container spec (multi-config, Feature capabilities, credential settings); Claude Code network endpoints + container login; Docker Desktop Enhanced Container Isolation; hardened images × Features; vendor data terms
- [ ] **S1** Hook payload capture + T0 (harness-enforced denies) + T19 (hook `ask` vs personal allow)
- [ ] **S2** Strict usability with the *current* binary: 3 real tasks in VS Code (the core bet)
- [ ] **S3** Hand-built agent container on Docker Desktop/WSL2 (TC1–TC12)
- [ ] **S4** Hand-built sidecar on a real team compose repo (TS1–TS5)
- [ ] **S5** Docker Sandbox evaluation (TX1–TX4)
- [ ] **S6** Red-team baseline: default Claude Code vs hand-built strict + container
- [ ] **S7** Copilot in the agent container with a no-pilot custom agent (TP1–TP3)
- [ ] **S8** Repo-on-`C:\` case-insensitivity bypass check (G15)
- [ ] Pilot (2–3 engineers, ~1 week), threat-model security review, AI-policy-owner sign-off
- [ ] Decide gates G1–G7 and open decisions D9, D26, D27 → record in plan §2

### Milestone 1: first release, "Claude in containers, strict" (plan §6.2)

- [ ] **PR 1** `refactor(policy): extract pure decision functions` (G1)
- [ ] **PR 2** `fix(policy): resolve symlinks, normalize paths, detect case-insensitive filesystems` + Windows CI (G3, G10, G15)
- [ ] **PR 3** `fix(policy): evaluate every segment of compound shell commands` (G2, G11)
- [ ] **PR 4** `feat(config)!: policy schema v2 with strict parsing and migrate` (G5, G7)
- [ ] **PR 5** `feat(policy): protect agent configuration and host-executed files` (G8)
- [ ] **PR 6** `fix(search): filter denied paths from search results` (G6)
- [ ] **PR 7** `feat(cli): add sync framework with manifest, remove, eject` (G9)
- [ ] **PR 8** `feat(sync): add Claude target with strict and balanced profiles`
- [ ] **PR 9** `feat(hook): add Claude PreToolUse enforcement hook` — approvals, unknown-deny, `require_container`, audit log
- [ ] **PR 10** `feat(devcontainer): add no-pilot Dev Container Feature` — agent/cli modes, firewall, credential scrub, checksums, GHCR, multi-package release
- [ ] **PR 11** `feat(init): detect layout and derive agent environment` — single / sidecar-image / sidecar-compose, derivation report, governance scaffolding
- [ ] **PR 12** `feat(doctor): add posture checks`
- [ ] **PR 13** `feat(tools): improve MCP tool ergonomics for Claude` (G12)
- [ ] **PR 14** `test: add example repos and canary suite`
- [ ] **PR 15** `docs: document control-plane posture and setup` — README split, security model, policy reference, control matrix (G13)
- [ ] Release via release-please on et-do (proposed 2.0.0, D26); Feature published to GHCR

### Milestone 2 (ordered after Phase 0 gates)

- [ ] Copilot sync target (may move to M1, gate G6)
- [ ] Docker Sandbox containment target (gate G4)
- [ ] `Assisted-by` commit trailer helper from the audit log
- [ ] PowerShell/cmd parsing (native Windows hosts); balanced-profile Grep rewrite; plugin; VM containment

---


## `#read` — read files and editor state

- [x] `read/readFile` — read the content of a file (mirrors `read_file`)
- [x] `read/listDirectory` — list the contents of a directory (mirrors `list_dir`)
- [x] `read/terminalLastCommand` — get the last terminal command and its output (mirrors `terminal_last_command`)
- [ ] `read/terminalSelection` — get the current terminal selection (mirrors `terminal_selection`; not on the standalone-server roadmap because it requires VS Code terminal UI integration)
- [ ] VS Code bridge mode for execute/read terminal and diagnostics tools (`target=vscode` / `source=vscode`) with managed fallback for standalone use — WIP on unmerged branch `feat/vscode-bridge` (`aa4d043`)
- [x] `read/problems` — get workspace errors and warnings from diagnostics (mirrors `get_errors`)
- [x] `read/getNotebookSummary` — list notebook cells and their metadata (mirrors `copilot_getNotebookSummary`)
- [x] `read/readNotebookCellOutput` — read the output of a notebook cell execution (mirrors `read_notebook_cell_output`)


## `#search` — search the workspace

- [x] `search/fileSearch` — find files by glob pattern (mirrors `file_search`)
- [x] `search/textSearch` — full-text / regex search across files (mirrors `grep_search`)
- [x] `search/codebase` — relevance-ranked lexical workspace search (closest standalone equivalent to `semantic_search`)
- [x] `search/changes` — list current source control changes (mirrors `get_changed_files`)
- [x] `search/usages` — find textual symbol usages across files (closest standalone equivalent to `vscode_listCodeUsages`)


## `#edit` — write files and workspace structure

- [x] `edit/createFile` — create a new file with given content (mirrors `create_file`)
- [x] `edit/createDirectory` — create a new directory (mirrors `create_directory`)
- [x] `edit/editFiles` — apply targeted string-replacement edits to one or more files (mirrors `replace_string_in_file` / `multi_replace_string_in_file`)
- [x] `edit/renameSymbol` — lexical symbol rename across the workspace (closest standalone equivalent to `vscode_renameSymbol`)
- [x] `edit/editNotebook` — insert, delete, or modify notebook cells in persisted `.ipynb` JSON (closest standalone equivalent to `edit_notebook_file`)
- [x] `edit/createNotebook` — create a new Jupyter notebook file (closest standalone equivalent to `create_new_jupyter_notebook`)


## `#execute` — run code and commands

- [x] `execute/runInTerminal` — run a shell command in a terminal (mirrors `run_in_terminal`)
- [x] `execute/listTerminals` — list tracked terminal sessions (no direct Copilot equivalent)
- [x] `execute/getTerminalOutput` — get output from a running async terminal session, including optional byte-range reads (mirrors `get_terminal_output`)
- [x] `execute/sendToTerminal` — send input to a persistent terminal session (mirrors `send_to_terminal`)
- [x] `execute/killTerminal` — terminate a terminal session (mirrors `kill_terminal`)
- [x] `execute/runNotebookCell` — execute notebook code cells up to a target cell and persist outputs (closest standalone equivalent to `run_notebook_cell`)
- [x] `execute/createAndRunTask` — create/update `.vscode/tasks.json` and run shell task commands (closest standalone equivalent to `create_and_run_task`)
- [x] `execute/runTests` — run tests across Go (`go test`), Python (`pytest`), and Node (`npm test`) with subset targeting, language selection/inference, and coverage mode support
- [x] `execute/testFailure` — return failure details from the most recent `execute_runTests` run (standalone equivalent to `test_failure`)
- [ ] Response verbosity controls for tool outputs (`compact`/`detailed`/`raw`) so Copilot Chat views are easier to review while preserving full diagnostics on demand

## `#browser` — headless browser (go-rod / chromedp)

All browser tools drive a real Chrome/Chromium instance via the DevTools Protocol.
No VS Code dependency — works as a standalone MCP server.

- [ ] `browser/navigate` — navigate to a URL
- [ ] `browser/readContent` — extract the readable text content of the current page
- [ ] `browser/screenshot` — take a screenshot of the current page or a specific element
- [ ] `browser/click` — click on a page element by selector or coordinate
- [ ] `browser/type` — type text into a focused input or element
- [ ] `browser/hover` — hover over an element
- [ ] `browser/drag` — drag from one coordinate to another
- [ ] `browser/handleDialog` — accept or dismiss browser dialogs (alert/confirm/prompt)
- [ ] `browser/scroll` — scroll the page or a specific element

## `#web` — lightweight web fetch (no browser required)

- [x] `web/fetch` — fetch and extract text content from a public URL (closest standalone equivalent to `fetch_webpage`)

## `#vscode` — VS Code API and workspace metadata

- [ ] `vscode/runCommand` — execute a VS Code command by ID (mirrors `run_vscode_command`)
- [ ] `vscode/getVSCodeAPI` — query VS Code API documentation (mirrors `get_vscode_api`)
- [ ] `vscode/askQuestions` — present clarifying questions to the user via the UI (mirrors `vscode_askQuestions`)
- [ ] `vscode/installExtension` — install a VS Code extension by ID (mirrors `install_extension`)
- [ ] `vscode/searchExtensions` — search the extension marketplace (mirrors `vscode_searchExtensions_internal`)
- [ ] `vscode/getProjectSetupInfo` — get scaffolding instructions for a project type (mirrors `get_project_setup_info`)

## `#agent` — subagent delegation

- [ ] `agent/runSubagent` — delegate a task to an isolated subagent context (mirrors `runSubagent`)

## `#workspace` — workspace management

- [ ] `workspace/createWorkspace` — scaffold a new VS Code workspace (mirrors `create_new_workspace`)

## `#image` — image context

- [ ] `image/viewImage` — read and describe an image file (mirrors `view_image`)

---

## Infrastructure (not tools, but required for all of the above)

- [x] Config loading (`internal/config`) — user + project YAML, merge, policy check
- [x] Server bootstrap (`internal/server`) — `mcp-go` MCPServer wired to stdio
- [x] Policy middleware — shared `enforce(cfg, toolName, path)` helper used by every tool handler
- [x] Deny pattern matching — glob matching for `deny_patterns` (e.g. `path/filepath.Match` or `doublestar`)
- [ ] Companion VS Code extension bridge (extension-host localhost server for `/terminal/*` and `/read/problems`) — WIP on unmerged branch `feat/vscode-bridge` (`aa4d043`, `extensions/no-pilot-vscode-bridge/`). **Parked** for security reasons (plan D25).
- [ ] Extension packaging and publishing pipeline (Marketplace + optional Open VSX) — WIP on `feat/vscode-bridge` (`.github/workflows/publish-vscode-bridge-extension.yml`)
- [ ] Integration test harness — in-process client helpers shared across tool test files

## Documentation

- [ ] Add security-focused docs for running local LLMs via Ollama with Copilot (where supported), Roo, or Cline to strengthen local execution/data boundaries and reduce cloud exposure
