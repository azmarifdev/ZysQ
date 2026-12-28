# ZysQ Phase 1 Documentation Index (`README.md`)

> **ZysQ** is an original, open-source (MIT / Apache-2.0), local-first multi-agent desktop workspace for Linux built with **Tauri v2 + Rust + React/TypeScript + Tailwind CSS v4 + SQLite**.
>
> All documents below are the result of a clean-room architecture study of `/home/azmarif/OpenHQ.deb` and `/usr/bin/openhq` using the **REA MCP Server** (`rea-agents` `7.2.0`), with strict separation between **Observed Facts**, **Inferred Architecture**, **Clean-Room ZysQ Design**, and **Recorded REA Unknowns**.

---

## Documentation Map

| Document | Purpose |
| :--- | :--- |
| [ARCHITECTURE.md](file:///data/Code/ZysByte/ZysQ/docs/ARCHITECTURE.md) | High-level system architecture, REA provenance, 2-crate Rust split, hybrid IPC, SQLite overview, and open unknowns |
| [DESIGN.md](file:///data/Code/ZysByte/ZysQ/docs/DESIGN.md) | Exact dark-glass CSS tokens (`:root` / `.dark`), shared component classes, Kanban colors, spatial 3D/2D office (`<crew-office>`), and screen inventory |
| [SANDBOX.md](file:///data/Code/ZysByte/ZysQ/docs/SANDBOX.md) | Linux `bwrap` + `socat` broker wire protocol, AppArmor profile, HTTP CONNECT allowlist proxy, output shortener, Chromium sandbox, and 14-rule secret scanner |
| [PROVIDERS_AND_PLUGINS.md](file:///data/Code/ZysByte/ZysQ/docs/PROVIDERS_AND_PLUGINS.md) | 16-provider matrix (6 CLI, 5 API, 5 local), structured JSON-Schema output contract, token/cost metering, and 30+ MCP plugin catalog |
| [IPC_AND_DATA_MODEL.md](file:///data/Code/ZysByte/ZysQ/docs/IPC_AND_DATA_MODEL.md) | Complete 183-command RPC API reference, direct PTY/WebView IPC, and effective v25 SQLite schema dictionary (30 tables) |
| [ORCHESTRATION.md](file:///data/Code/ZysByte/ZysQ/docs/ORCHESTRATION.md) | 6 core roles + department personas, project/task state machines, Plan/PR/Output `marks` loops, element pointing, skills, memory, routines |
| [SPEC.md](file:///data/Code/ZysByte/ZysQ/docs/SPEC.md) | Clean-room MVP specification (v0.1 vs v0.2/v0.3+ scope, threat model, acceptance criteria) |
| [ROADMAP.md](file:///data/Code/ZysByte/ZysQ/docs/ROADMAP.md) | Vertical-slice implementation plan (Slice 0 → Slice 6) with verification checklists |
| [rea-evidence-bundle.json](file:///data/Code/ZysByte/ZysQ/docs/evidence/rea-evidence-bundle.json) | Exported canonical REA MCP evidence bundle (942,583 B, 36 records, 11 unknown revisions across 7 unknowns) |

---

## REA Unknown Resolution Summary

| Status | Count | Details |
| :--- | :---: | :--- |
| **Resolved (`verified`)** | 1 | `unk_465e4df3...` (`libgsttauriasset.so` GStreamer `gst-plugin-tauri` asset source) |
| **Investigating** | 3 | `unk_aa2bdddb...` (`bwrap`+`socat`), `unk_ea44302d...` (HTTP CONNECT proxy), `unk_9579c8d0...` (providers & MCP plugins) — deep static details recovered; dynamic edge cases remain |
| **Open** | 3 | `unk_483dd2d9...` (Hopper 120s timeout on stripped ELF), `unk_b8ad31ca...` (scheduler/prompts), `unk_f3babfdf...` (macOS/Windows parity) |
