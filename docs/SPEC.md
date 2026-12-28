# ZysQ Clean-Room MVP Specification (`SPEC.md`)

> **Product**: **ZysQ** — An original, open-source (MIT / Apache-2.0), local-first multi-agent desktop workspace for Linux, built with **Tauri v2 + Rust + React/TypeScript + Tailwind CSS v4 + SQLite**.

---

## 1. Product Vision & Open-Source Principles

1. **Local-First & Zero Telemetry**: All project state, conversations, task boards, plans, diffs, and usage logs live in a single local SQLite WAL database (`~/.local/share/zysq/zysq.db`). No cloud account, license server, or analytics phone-home.
2. **BYOK & BYO-CLI**: Bring your own API keys (Anthropic, OpenAI, Google Gemini, xAI), local models (Ollama), or existing CLI coding agents (`claude`, `codex`, `gemini`, `opencode`).
3. **Defense-in-Depth Sandboxing**: Every autonomous agent command runs inside a Linux `bubblewrap` (`bwrap`) sandbox scoped to an isolated Git worktree, with `socat` host-brokered tool mediation and an explicit HTTP/HTTPS allowlist proxy.
4. **Human-in-the-Loop Governance**: Agents propose **Plans** and **Pull Requests**; the user reviews inline diffs and attaches line/block annotations (`marks`) before anything merges into `main`.
5. **Exact Visual Craft**: Implements the dark-glass aesthetic, tokens, and spatial ergonomics specified in [DESIGN.md](file:///data/Code/ZysByte/ZysQ/docs/DESIGN.md).

> **Deep-Dive References**: [README.md](file:///data/Code/ZysByte/ZysQ/docs/README.md) · [SANDBOX.md](file:///data/Code/ZysByte/ZysQ/docs/SANDBOX.md) · [PROVIDERS_AND_PLUGINS.md](file:///data/Code/ZysByte/ZysQ/docs/PROVIDERS_AND_PLUGINS.md) · [IPC_AND_DATA_MODEL.md](file:///data/Code/ZysByte/ZysQ/docs/IPC_AND_DATA_MODEL.md) · [ORCHESTRATION.md](file:///data/Code/ZysByte/ZysQ/docs/ORCHESTRATION.md)

---

## 2. Target Technology Stack

| Layer | Choice | Rationale |
| :--- | :--- | :--- |
| **Desktop Host** | Tauri v2 (`src-tauri`) | Native WebKitGTK windowing, `Channel` streaming, zero Electron overhead |
| **Domain Core** | Rust crate (`crates/zysq-core`) | Testable headless engine, SQLite, Git, `bwrap` sandbox, provider adapters |
| **Frontend UI** | React 19 + TypeScript (strict) | Component ecosystem, strong typing for IPC & state |
| **Styling** | Tailwind CSS v4 | Exact `@theme` / `.dark` tokens from `DESIGN.md` |
| **Persistence** | SQLite (`rusqlite` bundled, WAL) | Single-file ACID storage, versioned `PRAGMA user_version` migrations |
| **Terminal** | `portable-pty` + `xterm.js` | Native PTY with `term_seen` backpressure flow control |
| **Code / Diff** | Shiki (or CodeMirror 6) | Fast syntax highlighting & inline diff annotations |

---

## 3. Core Domain Concepts & State Machines

### 3.1 Agent Roster (Default 6 Roles)
Each workspace ("Office") has a customizable team of agents, each bound to a **Role**, **Display Name**, **Avatar Color** (from the 15-color palette), **Provider + Model**, and **System Prompt**:
1. `lead` — **Lead**: Converses with the user, clarifies goals, proposes project plans.
2. `research` — **Researcher**: Explores codebase, docs, and requirements before planning.
3. `plan` — **Planner**: Breaks approved goals into ordered Epics, Features, and Tasks with acceptance criteria.
4. `make` — **Builder**: Executes tasks inside an isolated Git worktree + `bwrap` sandbox.
5. `test` — **Tester**: Runs test suites, reproduces bugs, verifies acceptance criteria.
6. `review` — **Reviewer**: Audits diffs, checks for regressions/secrets, and prepares PRs for user merge.

### 3.2 Project Lifecycle
```
ideation ──▶ researching ──▶ planning ──▶ awaiting_approval ──▶ executing ──▶ paused / done
```
- `auto_approve` flag (default `false`) allows skipping manual plan confirmation for trusted workflows.

### 3.3 Task Board State Machine
```
todo ──▶ building ──▶ testing ──▶ reviewing ──▶ done
            │                         │
            ▼                         ▼
         blocked               (changes requested)
            │                         │
            └─────────────────────────┴──▶ building
```
- **Task Fields**: `id`, `project_id`, `number`, `epic_id`, `feature_id`, `title`, `description`, `criteria`, `assignee`, `priority` (`low` | `normal` | `high` | `urgent`), `status`, `subtasks` (JSON), `needs` (dependency IDs), `rounds`, `returns`, `question` (when `blocked` on user input), `worktree_branch`.

### 3.4 Reviewable Artifacts (`plans`, `pulls`, `outputs`)
- Each artifact supports **inline annotations (`marks`)** anchored to `(file, line, last_line, quote, wish, state: 'open' | 'resolved', answer)`.
- Clicking **Request Changes** dispatches open `marks` back to the assigned agent; the agent resolves them in its worktree and updates `answer`.

---

## 4. Functional Requirements (MVP v0.1 vs Post-MVP)

| Capability | MVP (v0.1) | v0.2 | v0.3+ |
| :--- | :--- | :--- | :--- |
| **Workspace & Projects** | Single local office, multi-project add/open/rename/delete | Multi-office switcher | Export/import workspace bundles |
| **Standalone Chats & Project Talks** | Streaming markdown bubbles, file attachments, suggestion pills | Voice dictation hook, message branching | — |
| **Providers (BYOK / Local / CLI)** | Ollama (local), Anthropic API, OpenAI API, Gemini API, Claude Code CLI, OpenCode CLI | Codex CLI, Gemini CLI, xAI Grok | Custom OpenAI-compatible endpoints |
| **Kanban Board & Orchestration** | 5-column board, manual + Lead/Planner task creation, sequential & bounded concurrent (`N=2..4`) execution | Epic grouping, dependency auto-unblock, retry limits | Custom workflow templates |
| **Git Worktrees & Diff/PR Review** | Per-task branch/worktree, unified/split diff, inline `marks`, secret scan, local merge | Optional `gh` CLI / GitHub PR sync | Stacked PRs |
| **Linux Sandboxing** | `bwrap` (`--unshare-user/pid/net`), `socat` `/in/s` broker, AppArmor check, HTTP CONNECT allowlist proxy | Per-role mount profiles (`research`=ro, `make`=worktree rw) | Seccomp-BPF filter profile |
| **Files & Integrated Terminal** | Project file tree, syntax viewer, `xterm.js` PTY (`Ctrl+J`) | In-app file editing & save | LSP diagnostics |
| **Token & Cost Metering** | Per-request token logging (`usage`), monthly summary (`paid`) | Per-project budget cap & soft-stop | — |
| **Memory, Skills, Routines, MCP** | Project `memory` notes + basic `skills` markdown snippets | MCP server manager (`.mcp.json`), `routines` cron | 2D/3D Spatial Office Canvas (`office.js`) |

---

## 5. Security & Sandboxing Specification (Threat Model)

1. **Filesystem Isolation**:
   - Host `/usr`, `/lib`, `/lib64`, `/bin`, `/etc/ssl/certs`, and `/etc/resolv.conf` are mounted read-only (`--ro-bind`).
   - Host `$HOME` (SSH keys, `~/.aws`, browser profiles, other repos) is **never** mounted inside the sandbox.
   - Only the task's dedicated Git worktree and an ephemeral `/tmp` (`--tmpfs /tmp`) are writable (`--bind`).
2. **Network Isolation**:
   - `--unshare-net` disables all direct network interfaces inside `bwrap`.
   - When network access is enabled for a task (e.g., package install), `HTTP_PROXY` / `HTTPS_PROXY` point to a localhost/Unix-socket HTTP CONNECT proxy in `zysq-core` that enforces a user-editable **domain allowlist** (default: `crates.io`, `static.crates.io`, `registry.npmjs.org`, `pypi.org`, `proxy.golang.org`, `github.com`).
3. **Host-Brokered Tool Gate (`socat`)**:
   - Commands requiring host mediation serialize `pid`, `cwd`, `argc`, `argv` NUL-delimited to `/in/s` via `socat`, where `zysq-core::guard` validates policy and returns stdout/stderr + exit code via `/in/codes/<pid>`.
4. **Pre-PR Secret Scanner**:
   - Every diff is scanned before PR creation against known key/token regexes (`sk-ant-`, `sk-`, `ghp_`, `AKIA`, `xox[abeoprs]-`, `BEGIN .* PRIVATE KEY`); matches block auto-push and surface a destructive warning banner.
5. **AppArmor Preflight**:
   - On startup on Ubuntu/Debian, `zysq-core` tests `bwrap --ro-bind / / true`; if blocked by `apparmor_restrict_unprivileged_userns`, the UI displays a one-click copyable `sudo cp ... /etc/apparmor.d/bwrap && sudo systemctl reload apparmor` setup dialog.

---

## 6. Clean-Room IPC Contract & SQLite Schema (MVP Subset)

### 6.1 Typed IPC Contract
- **Domain RPC**: `invoke("call", { command: RpcCommand }) -> RpcResult` (tagged Rust enum serialized with `serde(tag = "cmd", rename_all = "snake_case")`).
- **Invalidation Event**: Backend emits `"state:changed"` (`{ scope: "home" | "project" | "board" | "chat" | "pull", id?: number }`) to trigger targeted React Query invalidation.
- **PTY Streaming**:
  - `term_open(id, project_id, path, cols, rows, on_data: Channel<Vec<u8>>)`
  - `term_write(id, bytes)` / `term_seen(id, byte_count)` / `term_resize(id, cols, rows)` / `term_close(id)`

### 6.2 Initial SQLite Schema (`PRAGMA user_version = 1`)
Core MVP tables: `settings`, `agents`, `projects`, `epics`, `features`, `tasks`, `work`, `talks`, `messages`, `chats`, `chat_messages`, `pulls`, `pull_marks`, `plans`, `plan_marks`, `memory`, `skills`, `usage`.
All foreign keys use `ON DELETE CASCADE` (or `SET NULL` for optional links) with `PRAGMA foreign_keys = ON` and `PRAGMA journal_mode = WAL`.

---

## 7. Non-Functional Requirements & Acceptance Criteria

- **Cold Start**: `< 1.5s` from launch to interactive workspace on Linux x86-64.
- **UI Responsiveness**: `60fps` animations and panel resizing; PTY output at 10MB/s must not freeze the WebView (enforced via `term_seen` backpressure).
- **Crash Safety**: SQLite WAL mode + active task `session` IDs allow resuming interrupted work on restart.
- **Testability**: `zysq-core` has zero Tauri/GTK dependencies and passes `cargo test` headlessly in CI (covering migrations, task state machine, secret scanner, and `bwrap` boundary tests).
