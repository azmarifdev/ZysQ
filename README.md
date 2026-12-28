# ZysQ

**ZysQ** is an original, open-source, local-first multi-agent desktop workspace for Linux, built with **Tauri v2 + Rust + React/TypeScript + Tailwind CSS v4 + SQLite**.

> **Status**: Phase 1 (Clean-room architecture study, design system, MVP specification, and vertical-slice roadmap) is complete. Phase 2 implementation begins at Slice 0.

---

## Core Capabilities

- **6-Role Agent Team**: `lead`, `research`, `plan`, `make`, `test`, and `review` collaborating on Epics, Features, and Kanban Tasks.
- **Defense-in-Depth Linux Sandboxing**: Isolated Git worktrees per task inside `bubblewrap` (`--unshare-user`, `--unshare-pid`, `--unshare-net`), `socat` host-brokered tool execution, HTTP CONNECT domain allowlist proxy, and a 14-rule pre-PR secret scanner.
- **16-Provider BYOK / Local / CLI Matrix**: Supports local models (Ollama, LM Studio, Jan, `llama.cpp`), direct APIs (Anthropic, OpenAI, Google Gemini, xAI, OpenRouter), and CLI coding agents.
- **Human-in-the-Loop Governance**: Reviewable Plans, Pull Requests/Diffs, and Outputs with inline line/block annotation threads (`marks`) before merging into `main`.
- **Atmospheric Dark-Glass Desktop UI**: High-contrast dark-glass surfaces (`#12151d` canvas, frosted panels), integrated `xterm.js` PTY terminal (`Ctrl+J`), diff drawer (`Ctrl+Shift+D`), Kanban board (`Ctrl+Shift+C`), file viewer (`Ctrl+Shift+F`), and embedded web preview (`Ctrl+T`).

---

## Documentation

| Document | Description |
| :--- | :--- |
| [docs/README.md](docs/README.md) | Master documentation index & REA unknown summary |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System architecture, 2-crate Rust split, hybrid IPC, and SQLite overview |
| [docs/DESIGN.md](docs/DESIGN.md) | Dark-glass CSS tokens, component specs, and spatial office stage |
| [docs/SANDBOX.md](docs/SANDBOX.md) | `bwrap` + `socat` broker, AppArmor profile, CONNECT proxy, and 14-rule secret scanner |
| [docs/PROVIDERS_AND_PLUGINS.md](docs/PROVIDERS_AND_PLUGINS.md) | 16-provider matrix, JSON-Schema output contract, cost metering, and MCP plugins |
| [docs/IPC_AND_DATA_MODEL.md](docs/IPC_AND_DATA_MODEL.md) | Complete IPC command reference and SQLite schema dictionary |
| [docs/ORCHESTRATION.md](docs/ORCHESTRATION.md) | Agent roles, project/task state machines, and Plan/PR/Output review loops |
| [docs/SPEC.md](docs/SPEC.md) | Clean-room MVP specification (v0.1 vs v0.2/v0.3+) |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Vertical-slice implementation plan (Slice 0 → Slice 6) |

---

## Local Development Prerequisites (Linux)

- **Rust** (stable toolchain via `rustup`: `rustc`, `cargo`, `rustfmt`, `clippy`)
- **Node.js** `>= 22` and **pnpm** `>= 10`
- **System Libraries**: `webkit2gtk-4.1`, `gtk3`, `openssl`
- **Sandbox Runtime**: `bubblewrap` (`bwrap`) and `socat` (on Ubuntu 24.04+, install the AppArmor `userns` profile)

---

## Git Workflow

ZysQ follows a **trunk-based workflow**:
- `main` is always kept green and protected.
- Every slice, feature, fix, or doc change is developed on a short-lived branch (`slice/<n>-<name>`, `feat/<topic>`, `fix/<topic>`, `docs/<topic>`), opened as a Pull Request, verified by GitHub Actions CI, and squash-merged into `main`.

See [CONTRIBUTING.md](CONTRIBUTING.md) for commit conventions and PR guidelines.

---

## License

MIT License — see [LICENSE](LICENSE).
