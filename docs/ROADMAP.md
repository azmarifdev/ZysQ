# ZysQ Vertical-Slice Implementation Roadmap (`ROADMAP.md`)

> **Strategy**: Build **ZysQ** in 7 vertical slices (Slice 0 through Slice 6). Every slice delivers a runnable, testable end-to-end increment—connecting **SQLite / `zysq-core` → Tauri IPC → React + Tailwind v4 UI**—rather than building horizontal layers in isolation.
>
> **References**: [README.md](file:///data/Code/ZysByte/ZysQ/docs/README.md) · [ARCHITECTURE.md](file:///data/Code/ZysByte/ZysQ/docs/ARCHITECTURE.md) · [DESIGN.md](file:///data/Code/ZysByte/ZysQ/docs/DESIGN.md) · [SANDBOX.md](file:///data/Code/ZysByte/ZysQ/docs/SANDBOX.md) · [PROVIDERS_AND_PLUGINS.md](file:///data/Code/ZysByte/ZysQ/docs/PROVIDERS_AND_PLUGINS.md) · [IPC_AND_DATA_MODEL.md](file:///data/Code/ZysByte/ZysQ/docs/IPC_AND_DATA_MODEL.md) · [ORCHESTRATION.md](file:///data/Code/ZysByte/ZysQ/docs/ORCHESTRATION.md) · [SPEC.md](file:///data/Code/ZysByte/ZysQ/docs/SPEC.md)

---

## Slice 0 — Foundation & Dark-Glass Design System Shell
- **Goal**: Bootable Tauri v2 desktop app on Linux with `zysq-core` workspace, SQLite WAL migrations, typed `call` IPC, `"state:changed"` event bus, and the exact dark-glass shell from `DESIGN.md`.
- **Key Modules & Files**:
  - `Cargo.toml` (workspace), `crates/zysq-core/{Cargo.toml,src/lib.rs,src/db/mod.rs,src/db/migrations.rs}`
  - `src-tauri/{Cargo.toml,tauri.conf.json,src/main.rs,src/commands.rs}`
  - `src/{index.css,App.tsx,lib/ipc.ts,components/layout/{SidebarRail.tsx,GlassWorkspace.tsx,SubHeader.tsx}}`
- **Verification**:
  - `cargo test -p zysq-core` (SQLite WAL + `user_version = 1` migration tests pass).
  - `npm run build` / `cargo tauri dev` launches `< 1.5s`, renders `#12151d` canvas, collapsible sidebar, `bg-[#10141e]/72 backdrop-blur-xl` main pane, and resizable split handle.
- **Dependencies**: None (initial slice).
- **Risk Mitigation**: Verify WebKitGTK `backdrop-filter` hardware/software rendering on Linux; provide crisp border/opacity fallback if compositor disables blur.

---

## Slice 1 — Provider Layer, Streaming Chat & Agent Roster
- **Goal**: Connect real AI providers (Ollama local + Anthropic/OpenAI/Gemini APIs + CLI runner stub), seed the 6-role Agent Roster, and ship working Standalone Chats + Project Talks with streaming markdown bubbles and token/cost metering.
- **Key Modules & Files**:
  - `crates/zysq-core/src/providers/{mod.rs,ollama.rs,anthropic.rs,openai.rs,gemini.rs,cli.rs}`
  - `crates/zysq-core/src/keys/{mod.rs,usage.rs}`
  - `src/components/chat/{ChatStream.tsx,MessageBubble.tsx,ComposerBar.tsx,SuggestionPills.tsx}`
  - `src/components/settings/{ProvidersModal.tsx,TeamRosterModal.tsx}`
- **Verification**:
  - Unit tests for SSE/NDJSON stream parsing & `usage` token accounting in `zysq-core`.
  - Manual UI check: Configure Ollama or API key, send prompt in "New chat", observe `.awaited` shimmer → streaming `#1b2232/90` bubble, and verify `usage` row persisted across app restart.
- **Dependencies**: Slice 0.
- **Risk Mitigation**: Store API keys via `0600`-permissioned local config (with optional `secret-service` keyring) so headless/minimal Linux WMs without a keyring daemon still work cleanly.

---

## Slice 2 — Project Workspace, Git Worktrees, File Viewer & Integrated PTY
- **Goal**: Onboard local Git repositories as Projects, browse files with syntax highlighting, manage per-task Git worktrees, and open an interactive `xterm.js` PTY terminal (`Ctrl+J`) with backpressure flow control.
- **Key Modules & Files**:
  - `crates/zysq-core/src/project/{mod.rs,git.rs,worktree.rs,files.rs}`
  - `src-tauri/src/term.rs` (`portable-pty` + `Channel<Vec<u8>>` + `term_seen`)
  - `src/components/files/{FileTreeDrawer.tsx,CodeViewer.tsx}` (`Ctrl+Shift+F`)
  - `src/components/terminal/TerminalDrawer.tsx` (`xterm.js` + `addon-fit`, `Ctrl+J`)
- **Verification**:
  - `cargo test -p zysq-core` (create/clean Git worktree, list files ignoring `.git`).
  - Manual UI check: Press `Ctrl+J`, run `seq 1 100000` in terminal—verify smooth output without UI freeze (`term_seen` ACK working) and clean PTY teardown on drawer close.
- **Dependencies**: Slice 0.
- **Risk Mitigation**: Enforce bounded ring-buffer / `term_seen` window (e.g., 64 KiB in-flight) to prevent WebKitGTK IPC saturation.

---

## Slice 3 — Linux Sandboxing (`bubblewrap` + `socat` + Allowlist Proxy)
- **Goal**: Isolate all agent shell/CLI execution inside `bwrap` (`--unshare-user --unshare-pid --unshare-net --new-session`) scoped strictly to the task's Git worktree, with `socat` Unix-socket mediation, AppArmor preflight, and an HTTP CONNECT allowlist proxy.
- **Key Modules & Files**:
  - `crates/zysq-core/src/guard/{mod.rs,bwrap.rs,broker.rs,proxy.rs,secrets.rs,shortener.rs}` (14-rule secret scanner + pure-Rust output shortener `1200B/2500B/2500B`)
  - `packaging/apparmor-bwrap` (Ubuntu 24.04+ `userns` profile)
  - `src/components/settings/SandboxModal.tsx` (status badge, domain allowlist editor, AppArmor setup helper)
- **Verification**:
  - Automated integration tests in `zysq-core`:
    1. Attempting to read `~/.ssh` or write outside the worktree inside `bwrap` fails (`Permission denied` / `ENOENT`).
    2. Direct TCP/DNS egress fails (`--unshare-net`); `HTTP_PROXY` allows `github.com` and blocks unapproved domains (`403 Forbidden`).
    3. `socat` `/in/s` broker executes an allowed command and writes exact exit code to `/in/codes/<pid>`.
    4. Secret scanner flags `sk-ant-...` and `ghp_...` test fixtures.
- **Dependencies**: Slice 2 (Git worktrees).
- **Risk Mitigation**: Detect missing `bwrap`/`socat` or Ubuntu AppArmor `userns` restriction at startup with actionable guided remediation rather than silent failure.

---

## Slice 4 — Multi-Agent Orchestration Engine & Kanban Board
- **Goal**: Implement the Lead → Researcher → Planner → Builder → Tester → Reviewer orchestration loop and the 5-column Kanban Board (`Todo`, `Building`, `Testing`, `Reviewing`, `Done`) with Plan approval gates and bounded concurrent task execution.
- **Key Modules & Files**:
  - `crates/zysq-core/src/work/{engine.rs,scheduler.rs,plans.rs,prompts/*.rs}`
  - `src/components/board/{KanbanBoard.tsx,TaskCard.tsx,TaskDetailModal.tsx}` (`Ctrl+Shift+C`)
  - `src/components/plan/PlanReviewModal.tsx` (Approve / Request Changes)
- **Verification**:
  - State-machine unit tests (`todo -> building -> blocked -> building -> testing -> reviewing -> done`, dependency blocking via `needs`).
  - End-to-end test: Ask Lead to build a small feature → Planner generates Plan → User approves → Builder executes in sandboxed worktree → Tester runs tests → Task moves to `Reviewing`.
- **Dependencies**: Slices 1, 2, 3.
- **Risk Mitigation**: Enforce per-task round/retry caps (`rounds`, `returns`) and a global concurrency semaphore (`max_concurrent_tasks`) to prevent runaway loops or CPU/API exhaustion.

---

## Slice 5 — Diff / PR Review, Inline Annotations (`marks`) & Outputs
- **Goal**: Provide a GitHub-grade local Pull Request & Diff viewer (`Ctrl+Shift+D`) with inline line/range annotations (`pull_marks`), agent fix-and-respond loops, secret-scan gate, and clean merge into the target branch.
- **Key Modules & Files**:
  - `crates/zysq-core/src/work/{pulls.rs,outputs.rs}` + `crates/zysq-core/src/project/diff.rs`
  - `src/components/changes/{ChangesDrawer.tsx,DiffViewer.tsx,InlineMarkThread.tsx}` (`Ctrl+Shift+D`)
- **Verification**:
  - Unit tests for unified diff parsing, line-range `mark` anchoring, and merge conflict detection.
  - Manual UI check: Add inline `mark` on line 12 of a task diff → click **Request Changes** → Builder patches line 12 and replies → User clicks **Approve & Merge** → worktree merges cleanly and cleans up.
- **Dependencies**: Slice 4.
- **Risk Mitigation**: Run secret scanner (`secrets.rs`) before every PR creation and merge; surface destructive `#6b1f2a` alert if secrets are detected.

---

## Slice 6 — Memory, Skills, MCP Plugins, Routines & Spatial Workspace
- **Goal**: Complete the ecosystem with persistent Project Memory, reusable Markdown Skills, external MCP Server management (`.mcp.json`), scheduled Routines, embedded Web Preview (`Ctrl+T`), and an interactive 2D spatial workspace canvas behind the glass panels.
- **Key Modules & Files**:
  - `crates/zysq-core/src/{memory.rs,skills.rs,routines.rs,mcp/mod.rs}`
  - `src-tauri/src/web_preview.rs` (`Ctrl+T`)
  - `src/components/{memory/MemoryModal.tsx,skills/SkillsModal.tsx,plugins/PluginsModal.tsx,routines/RoutinesModal.tsx,spatial/SpatialStage.tsx}` (2D spatial stage + optional MIT/CC0 Three.js Rocketbox/PolyHaven 3D office)
- **Verification**:
  - MCP stdio/HTTP tool-call integration test against a mock MCP server.
  - Scheduled routine trigger test + Web Preview `Ctrl+T` local dev server inspection.
- **Dependencies**: Slices 1–5.
- **Risk Mitigation**: Keep MCP servers subject to explicit user opt-in and `guard/` policy checks before exposing tools to autonomous agents.
