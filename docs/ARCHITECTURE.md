# Clean-Room Architecture Study (`ARCHITECTURE.md`)

> **Study Scope**: Static, non-executing reverse-engineering study of the reference Linux desktop package `/home/azmarif/OpenHQ.deb` (`open-hq` `0.1.35`, `amd64`) and installed binary `/usr/bin/openhq`, conducted via the **REA MCP Server** (`rea-agents` `7.2.0`), to inform the clean-room architecture of **ZysQ**.
>
> **Epistemic Discipline**: Every claim below distinguishes **Observed** facts (directly backed by cited REA Evidence IDs or artifact bytes), **Inferred** architecture, **Clean-Room Adaptations** for ZysQ, and **Recorded Unknowns** (`unk_...`).

---

## 1. Artifact Provenance & REA Investigation Ledger

### 1.1 Inspected Artifacts & Evidence Records

| Artifact | SHA-256 | Format / Size | Key REA Evidence ID(s) |
| :--- | :--- | :--- | :--- |
| `/home/azmarif/OpenHQ.deb` | `423013fc12b0fc10c64b915468dd9c316015923f5ff228a76d2974724531467a` | Debian `ar` (`0.1.35`, `amd64`, 27,190,126 B) | `ev_5c82a1ddc57612b90fce8782836401609321d7308081d0eccc2c23f867acc8c5` (`inspect_deb_package`) |
| `/usr/bin/openhq` | `6d965d6f890298a9a187dbc90e311544bbd1150cd3693d79ec0ac05ae383ed03` | ELF64 x86-64 `ET_DYN` PIE, stripped (40,981,792 B) | `ev_31ffbaeb3016398f93a1bdbf901afef6389c0e7c10542e22876375633f711425` (`inspect_binary_hardening`), `ev_849b54c33b511af2952b6307ee0dcde97001190631f57ae9722a4655431ffe93` (`inspect_elf_dependencies`), `ev_bf57d1b5f38b69caf1e5576f43edafed5963f60acbf519344620c7e872a915a5` (`inspect_elf_notes`), `ev_e5bdae849f6a24917b19145188ba7b24d716954818da728940145d939b5fb27e` (`inspect_rust_binary`), `ev_d02a654057068219545d98c03f8c5f9a0e0a7a06d5c4a12995074f5049b2912b` (`inspect_with_objdump`), `ev_f39c74a7678eeb6f3c95be7d999a885ebf140c3ecb5f2d7cf26fc928bb23964f` (`inspect_native_exports`) |
| `/usr/lib/OpenHQ` | `4e64ebc097028b82bcc6988c7b64b467bad88cfbcc74575269e0a77325e3737d` (dir snapshot) | Desktop dir (2 entries) | `ev_bf8f053f088b6e206d430b0c57af9fe79ed6bdd02caef99cddb8d79cc0ad3c96` (`inspect_desktop_application`) |
| `/usr/lib/OpenHQ/gstreamer-1.0/libgsttauriasset.so` | `7e94585bd146e20022df4fee574f10967840bae9ded3b5099a13b182cdb0d2f8` | ELF64 shared object (194,696 B) | `ev_190abf404eea5c74c24fecdc61825001d39b78d92d7d7104be57aea75d432e7d` (`inspect_native_exports`), `ev_dfbcba4f9dc5dc2ad70c2bf76f47c0bd1d0e417fc9e2eeb1065e4093a9df1a83` (`inspect_file_strings`), `ev_20d7fcbcef01093b4ce3ad1eef22568a1263b1a2841ead981951bbdc521bdf9e` (`inspect_analysis_view`) |

> **Additional REA Evidence**: `ev_af7ff9c9d7881227a2d4a38468251c07243b3cadcac0f8a5fafc1d48f5661927` / `ev_1c09e10e6c96d429a52327f00cd1af9d14728fab87de9607e3a7f5ab089bba45` (`inspect_byte_entropy`: overall entropy `7.2645`, 16.18 MB high-entropy Brotli asset region in `.rodata`), `ev_2585ada0e02b2ee778504d353842e6be2906240ccc698e5ebda43b4698eae587` (`inspect_native_initializers`: `DT_INIT`, 3 `DT_INIT_ARRAY`, `DT_FINI`, 1 `DT_FINI_ARRAY`), and `ev_04651523e342e6718b0b8090eaea437e6270cc9987a445a48c3027c794fa8e08` (`inspect_artifact`). Canonical bundle exported to [rea-evidence-bundle.json](file:///data/Code/ZysByte/ZysQ/docs/evidence/rea-evidence-bundle.json).

### 1.2 Packaging, Hardening & Toolchain Observations
- **Debian Dependencies** (`ev_5c82a1ddc57612b90fce8782836401609321d7308081d0eccc2c23f867acc8c5`): `bubblewrap`, `socat`, `xdg-utils`, `libwebkit2gtk-4.1-0`, `libgtk-3-0`. Ships `/usr/share/openhq/apparmor-bwrap`, `/usr/share/applications/OpenHQ.desktop`, icons, and `libgsttauriasset.so`.
- **Dynamic Linkage** (`ev_36a36a20d12d6f46caa682c9799e2984c2148314a72cd198d9bf28a1351acd11`): 14 `DT_NEEDED` libraries (`libwebkit2gtk-4.1.so.0`, `libjavascriptcoregtk-4.1.so.0`, `libgtk-3.so.0`, `libgdk-3.so.0`, `libgdk_pixbuf-2.0.so.0`, `libcairo.so.2`, `libgobject-2.0.so.0`, `libglib-2.0.so.0`, `libgio-2.0.so.0`, `libsoup-3.0.so.0`, `libdbus-1.so.3`, `libgcc_s.so.1`, `libm.so.6`, `libc.so.6`). SQLite is statically linked (`rusqlite-0.37.0`).
- **Binary Hardening** (`ev_31ffbaeb3016398f93a1bdbf901afef6389c0e7c10542e22876375633f711425`): PIE enabled (`ET_DYN` + `DF_1_PIE`), NX enabled, Full RELRO (`PT_GNU_RELRO` + `BIND_NOW`), stack protector (`__stack_chk_fail`), fortify (`__memcpy_chk`), stripped (`SHT_SYMTAB` absent), CET IBT/SHSTK disabled.
- **Rust Stack** (observed Cargo registry paths in `.rodata` + `ev_e5bdae849f6a24917b19145188ba7b24d716954818da728940145d939b5fb27e`): `tauri-2.13.1`, `wry-0.58.2`, `tao-0.38.0`, `webkit2gtk-3.1.0`, `tokio-1.55.0`, `rusqlite-0.37.0`, `portable-pty-0.9.0`, `reqwest-0.13.5` + `hyper-1.13.1` + `rustls-0.23.49`, `serde-1.0.230`, `zbus-5.19.0`/`6.8.0`.
- **Reconstruction Obligation Ledger Status**: Canonical evidence bundle retrieved via `get_evidence_bundle` (22 records, 5 artifacts, 11 providers, 7 open unknowns). Calling `build_reconstruction_obligation_ledger` with a trimmed bundle fails closed with `evidence_integrity_mismatch` (`Evidence bundle sections are not canonical: artifacts`), and complete closure remains **blocked** by the 7 open `unk_...` records listed in Section 8.

---

## 2. High-Level Reference Architecture & Component Map

Static Rust source-path inspection in `.rodata` reveals a clean **two-crate workspace split**:
1. **`app/` (Tauri Desktop Shell)**: Thin OS/WebView adapter (`main.rs`, `commands.rs`, `term.rs`, `webs.rs`, `office.rs`, `update.rs`, `licence.rs`).
2. **`core/` (Headless Domain & Orchestration Engine)**: Pure Rust business logic, SQLite persistence, sandboxing, git/GitHub workflows, provider runners, and MCP service integration.

```mermaid
flowchart TD
    subgraph UI["WebKitGTK Frontend (Embedded Brotli Assets)"]
        MainUI["/main.js + /main.css (Dark Glass Workspace)"]
        Office3D["/office/office.js (Three.js + GLTFLoader)"]
        XTerm["xterm.js + addon-fit"]
    end

    subgraph Shell["app/ Crate (Tauri v2 Host)"]
        IPC["commands.rs (call RPC + Channel + WebView)"]
        PTY["term.rs (portable-pty)"]
        ChildWeb["webs.rs (Child WebView Preview)"]
    end

    subgraph Core["core/ Crate (Domain & Orchestration)"]
        AppLayer["app/ (calls, chats, talk, work, view)"]
        Board["board/ (store/office.rs, moves, edits, costs, routines)"]
        Work["work/ (engine, plans, pulls, outputs, prompts/*)"]
        Project["project/ (git, branches, diff, files, github, secrets)"]
        Guard["guard/ (sandbox/linux.rs, gate, walls, reach, aside)"]
        Tools["tools/ (claude, gemini, grok, opencode, muse, models)"]
        Keys["keys/ (local, provider, till/*)"]
        Plugins["services/plugins/ (connect, calls, known)"]
    end

    subgraph Infra["Host OS & External Boundaries"]
        SQLite[("SQLite WAL (openhq.db, v25)")]
        Bwrap["bubblewrap (bwrap) + AppArmor"]
        Socat["socat Unix Socket (/in/s)"]
        Providers["LLM APIs / Local Ollama / Agent CLIs / MCP"]
    end

    MainUI <-->|"__TAURI_INTERNALS__.invoke / listen('changed')"| IPC
    XTerm <-->|"term_open Channel<Uint8Array> + term_seen"| PTY
    IPC --> AppLayer
    AppLayer --> Board
    AppLayer --> Work
    Work --> Project
    Work --> Tools
    Work --> Guard
    Board --> SQLite
    Guard --> Bwrap
    Bwrap <-->|"NUL-delimited cmd args"| Socat
    Socat --> Guard
    Tools --> Providers
    Plugins --> Providers
```

### Observed Module Responsibilities
- **`core/src/board/`**: SQLite persistence (`store/office.rs`), task state transitions (`moves.rs`), line-level diffs/edits (`edits.rs`), token/USD cost accounting (`costs.rs`), scheduled routines (`routines.rs`).
- **`core/src/work/`**: Multi-agent orchestration loop (`engine.rs`), structured deliverables (`plans.rs`, `pulls.rs`, `outputs.rs`), browser automation/preview (`browser.rs`), role-specific system prompts (`prompts/{chat,checks,office,plan,pulls,talk,tasks}.rs`).
- **`core/src/guard/`**: Sandboxing & policy enforcement (`sandbox.rs`, `sandbox/linux.rs`, `gate.rs`, `walls.rs`, `reach.rs`, `aside.rs`, `hands.rs`).
- **`core/src/project/`**: Git worktree/branch management (`git.rs`, `branches.rs`), diffing (`diff.rs`), file operations (`files.rs`), GitHub PR sync (`github.rs`, `github_pulls.rs`), pre-PR secret scanning (`secrets.rs`), app launch detection (`apps.rs`, `launch.rs`).
- **`core/src/tools/` & `core/src/keys/`**: Provider adapters (`claude.rs`, `gemini.rs`, `grok.rs`, `opencode.rs`, `muse.rs`), model catalog (`models.rs`), local Ollama/API key & usage ledger (`local.rs`, `provider.rs`, `till/`).
- **`core/src/services/`**: MCP plugin connection & tool execution (`plugins/{mod,connect,calls,known}.rs`), mobile/Telegram bridge (`phone.rs`), social draft posts (`posts.rs`).

---

## 3. IPC & Event Data Flow

The frontend (`chunk-6BMRZ2AA.js`) communicates with Rust via a **hybrid IPC architecture**:

1. **Coarse Domain RPC (`call` + `"changed"`)**:
   - Almost all domain mutations and queries go through a single Tauri command: `invoke("call", { command: { cmd: "<name>", ... } })`.
   - 183 distinct `cmd` strings were observed (e.g., `home`, `project`, `add_project`, `add_task`, `move_task`, `say`, `chat`, `plan`, `pull`, `merge_pull`, `save_mark`, `get_sandbox`, `costs`, `plugins`).
   - Instead of pushing granular deltas over dozens of channels, the backend emits a lightweight `"changed"` event (`listen("changed", ...)`), triggering the UI to refresh active queries.
2. **High-Throughput PTY Streaming (`term_*`)**:
   - `term_open` registers a Tauri `Channel<Uint8Array>` (`printed`) for zero-overhead binary streaming from `portable-pty` to `xterm.js`.
   - `term_seen(id, bytes)` implements explicit **backpressure flow control** so fast terminal output cannot overwhelm WebKitGTK.
3. **Native Child WebView & OS Helpers**:
   - `web_open`, `web_place`, `web_go`, `web_close` + `"web"` event manage an embedded preview WebView positioned over a DOM placeholder rect.
   - `show_folder`, `open_terminal`, `open_editor`, `open_app`, `open_site`, `plugin:dialog|open/save`.

```mermaid
sequenceDiagram
    participant UI as React/WebKitGTK UI
    participant Tauri as app/commands.rs
    participant Core as core/work/engine.rs
    participant DB as SQLite (WAL)
    participant PTY as app/term.rs

    UI->>Tauri: invoke("call", { cmd: "move_task", ... })
    Tauri->>Core: dispatch command
    Core->>DB: UPDATE tasks / INSERT work
    Core-->>Tauri: emit("changed")
    Tauri-->>UI: "changed" event
    UI->>Tauri: invoke("call", { cmd: "project", ... })
    Tauri-->>UI: updated project snapshot

    UI->>PTY: invoke("term_open", { id, cols, rows, printed: Channel })
    PTY-->>UI: Channel.onmessage(Uint8Array)
    UI->>PTY: invoke("term_seen", { id, bytes })
```

---

## 4. SQLite Data Model (Observed Schema v25)

All 29 observed tables live in `openhq.db` with `PRAGMA user_version` migrations (observed 1 through 25):

```mermaid
erDiagram
    projects ||--o{ apps : has
    projects ||--o{ epics : has
    projects ||--o{ features : has
    projects ||--o{ tasks : has
    projects ||--o{ talks : has
    projects ||--o{ pulls : has
    projects ||--o{ plans : has
    projects ||--o{ outputs : has
    projects ||--o{ routines : has
    projects ||--o{ memory : has
    epics ||--o{ features : groups
    features ||--o{ tasks : owns
    tasks ||--o{ work : logs
    tasks ||--o{ comments : has
    pulls ||--o{ pull_tasks : links
    pulls ||--o{ pull_marks : annotated_by
    pulls ||--o{ pull_files : tracks
    plans ||--o{ plan_marks : annotated_by
    outputs ||--o{ output_marks : annotated_by
    chats ||--o{ chat_messages : contains
```

- **Workspace & Orchestration**: `projects` (`phase`, `request`, `research`, `proposal`, `auto_approve`, `budget`, `as_one`), `apps`, `epics`, `features`, `tasks` (`number`, `status`, `assignee`, `priority`, `criteria`, `subtasks`, `needs`, `feedback`, `rounds`, `returns`, `session`, `question`, `rests_on`), `work` (`role`, `helper`, `step`, `began`, `ended`).
- **Conversations & Activity**: `talks`, `messages`, `events`, `chats`, `chat_messages`.
- **Reviewable Artifacts & Inline Marks**: `pulls` + `pull_tasks` + `pull_files` + `pull_news` + `pull_marks`; `plans` + `plan_marks`; `outputs` + `output_marks`. Every `*_marks` table shares a consistent inline-annotation model (`file`, `before`, `line`, `last_line`, `quote`, `text`, `wish`, `state`, `round`, `whom`, `answer`, `again`).
- **Roster, Knowledge, Automation & Metering**: `agents` (`position`, `key`, `person`, `gone`), `skills`, `memory`, `routines`, `posts`, `sessions`, `usage`, `paid`, `settings`.

---

## 5. Linux Agent Sandboxing (`bubblewrap` + `socat` + AppArmor + Proxy)

Observed flags and scripts in `core/src/guard/sandbox/linux.rs` and `/usr/share/openhq/apparmor-bwrap`:

```mermaid
flowchart LR
    subgraph Host["Host Process (openhq / zysq)"]
        Broker["guard/gate.rs (Command Policy Broker)"]
        Proxy["Local HTTP/HTTPS Allowlist Proxy"]
        WT["Git Worktree (rw)"]
    end

    subgraph Sandbox["bubblewrap (--unshare-user --unshare-pid --unshare-net --new-session)"]
        Agent["Agent CLI / Shell"]
        Sock["/in/s (Unix Socket) + /in/codes/<pid>"]
    end

    Agent -->|"printf '%s\\0' $$ $PWD $# $@ | socat UNIX-CONNECT:/in/s"| Sock
    Sock <-->|"Host-mediated execution & exit code"| Broker
    Agent -->|"HTTP_PROXY / HTTPS_PROXY"| Proxy
    WT <-->|"--bind worktree"| Agent
```

1. **Namespace & Filesystem Isolation**:
   - Observed `bwrap` flags: `--unshare-user`, `--unshare-pid`, `--unshare-net`, `--new-session`, `--ro-bind` / `--ro-bind-try`, `--bind` / `--bind-try`, `--dev`, `--proc /proc`, `--tmpfs`.
   - **Ubuntu AppArmor Compatibility**: Ships `/usr/share/openhq/apparmor-bwrap` (`profile bwrap /usr/bin/bwrap flags=(unconfined) { userns, }`) so unprivileged user namespaces work on Ubuntu 24.04+ when installed to `/etc/apparmor.d/bwrap`.
2. **Host-Brokered Execution via `socat`**:
   - Inside the sandbox, a wrapper script serializes `$$`, `$PWD`, `$#`, and `"$@"` NUL-delimited into `/usr/bin/socat -t 0 'STDIN,ignoreeof!!STDOUT' 'UNIX-CONNECT:/in/s'`, then reads the exit status from `/in/codes/$$`.
   - This allows the host `guard/` layer to inspect, approve, or deny privileged/out-of-sandbox requests without granting the sandboxed process direct host capabilities.
3. **Network & Secret Controls**:
   - `--unshare-net` removes direct network interfaces inside `bwrap`; `HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY` route allowed traffic (e.g., package registries `crates.io`, `pypi.org`, `proxy.golang.org`, `github.com`) through a host proxy.
   - `core/src/project/secrets.rs` scans diffs before PR creation/GitHub push for credential patterns (`sk-ant-`, `ghp_`, `AKIA`, `xox*`, `PRIVATE KEY`).

---

## 6. Multi-Provider & MCP Integration Pattern

- **Dual Execution Model**:
  1. **CLI Agent Runners**: Wraps local installed CLIs (`claude`, `codex`, `gemini`, `grok`, `opencode`, `muse`) inside the `bwrap` sandbox with normalized environment variables and stream parsing.
  2. **Direct API & Local Providers**: HTTP/SSE clients (`reqwest` + `rustls`) for Anthropic (`anthropic-version: 2023-06-01`), OpenAI, Google Gemini (`/v1beta/models`), xAI Grok, and local **Ollama** (`/v1/models`, `num_ctx`).
- **MCP Plugin Bridge**: Discovers and connects external MCP servers (`.mcp.json` / `mcp_config.json`), persisting plugin state and routing tool calls through `core/src/services/plugins/`.

---

## 7. Clean-Room Adaptations for ZysQ

For **ZysQ**, we adopt the proven architectural strengths while removing proprietary/non-essential complexity:
- **Keep**: 2-crate Rust split (`crates/zysq-core` + `src-tauri`), Tauri v2 + React/TS + Tailwind v4 + bundled SQLite WAL, `bwrap` + `socat` Linux sandbox, git-worktree per-task isolation, unified `ProviderAdapter` trait, and Plan/PR/Output inline-`marks` review loops.
- **Simplify / Drop**: Drop proprietary licensing (`licence.rs`), subscription/paywall gates, auto-updater splash (`first.js`), `libgsttauriasset.so` GStreamer custom plugin, and defer the Three.js 3D office (`office.js`) to a post-MVP enhancement in favor of a crisp 2D spatial workspace canvas.

---

## 8. Open Questions & Recorded REA Unknowns

All unverified areas are tracked in the REA unknown registry (`rea:list_unknowns`) rather than guessed:

| REA Unknown ID | Domain | Severity | Status | Summary of Gap | ZysQ Clean-Room Resolution |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `unk_465e4df3002bec0c711d5c2a79ab3f0ae12ed3f11dba100c7960094cd0614c12` | `desktop-runtime` | `low` | **Resolved (Verified)** | `libgsttauriasset.so` confirmed as `gst-plugin-tauri` (`GstBaseSrc` + `GstURIHandler`) | Not needed in ZysQ MVP; standard WebKitGTK asset protocol |
| `unk_aa2bdddb00a12535743eeea28f987f3898b939d9c0f2fa2548ec582abb3db74b` | `sandboxing` | `high` | **Investigating** | Static mount paths, `socat` wrapper, & Perl shortener recovered; dynamic edge cases remain | See [SANDBOX.md](file:///data/Code/ZysByte/ZysQ/docs/SANDBOX.md) |
| `unk_ea44302d697de0fb9d9dc126039fa9574a82e5bd087fceddfff71f747cef5790` | `sandboxing` | `medium` | **Investigating** | HTTP CONNECT proxy (`200`/`403`/`502`) & 11 allowlisted hosts recovered; runtime TLS unverified | Pure-Rust `tokio` CONNECT proxy in `zysq-core::guard::proxy` |
| `unk_9579c8d07948005ac8be37d93d8fd1aa725e8f49eb2834343cfc7a3fac6c47a1` | `providers` | `medium` | **Investigating** | All 16 providers & 30+ MCP endpoints recovered; key encryption & SSE edge cases remain | See [PROVIDERS_AND_PLUGINS.md](file:///data/Code/ZysByte/ZysQ/docs/PROVIDERS_AND_PLUGINS.md) |
| `unk_483dd2d9fa59a6b316883a4fb5934e09513470551aed2fe686ccb09c1a1e0e0a` | `native-analysis` | `high` | **Open** | Hopper timed out at 120s on stripped 41 MB ELF; native CFGs unexamined | Design `zysq-core` cleanly from domain requirements |
| `unk_b8ad31caa6a4763e7f79ffca4d1990be188e7704e321f4dcfec4ad3d6adbfa3a` | `orchestration` | `medium` | **Open** | Exact scheduler concurrency, retry bounds, and prompt templates unverified | See [ORCHESTRATION.md](file:///data/Code/ZysByte/ZysQ/docs/ORCHESTRATION.md) |
| `unk_f3babfdf9f5f143e279149c2adb7f6f0f10b456fe5e03177eee5fb985ea10ee3` | `portability` | `low` | **Open** | macOS (`mac.rs`) & Windows sandbox helpers unobserved | Linux-first (`bwrap`+`socat`); trait-abstracted `SandboxBackend` |
