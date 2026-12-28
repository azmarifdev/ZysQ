# ZysQ Sandboxing & Security Architecture (`SANDBOX.md`)

> **Scope**: Deep technical specification of the multi-layer sandboxing, host-brokered tool execution, network egress proxy, output shortener, headless browser isolation, and pre-PR secret scanner observed in `/usr/bin/openhq` (`core/src/guard/*`, `core/src/project/secrets.rs`, `/usr/share/openhq/apparmor-bwrap`) and their clean-room design for **ZysQ**.

---

## 1. Defense-in-Depth Boundary Overview

```mermaid
flowchart TB
    subgraph Host["Host Process (ZysQ Rust Core)"]
        Gate["guard/gate.rs — Policy & Approval Gate"]
        Proxy["guard/proxy.rs — HTTP CONNECT Allowlist Proxy"]
        Scanner["project/secrets.rs — 14-Rule Diff Secret Scanner"]
        Worktree["Git Worktree (task/<num>-<slug>)"]
    end

    subgraph Bwrap["bubblewrap (bwrap --unshare-user --unshare-pid --unshare-net --new-session)"]
        Env["Sanitized Env (GIT_CONFIG_GLOBAL=/dev/null, ENV_SCRUB)"]
        Short["Output Shortener (head 1200B + errors 2500B + tail 2500B)"]
        Agent["Agent CLI / Build / Test Command"]
        Sock["/in/s (Unix Socket) + /in/codes/<pid>"]
    end

    Agent -->|"1. Tool / host-mediated cmd"| Short
    Agent -->|"2. NUL-delimited $$ $PWD $# $@ via socat"| Sock
    Sock <-->|"3. Policy check + stdout/stderr + exit code"| Gate
    Agent -->|"4. HTTP_PROXY / HTTPS_PROXY"| Proxy
    Worktree <-->|"5. --bind (rw) | host /usr,/lib --ro-bind"| Agent
    Worktree -->|"6. Pre-PR & Pre-Push scan"| Scanner
```

---

## 2. Linux `bubblewrap` (`bwrap`) Isolation

### 2.1 Observed Namespace & Mount Flags
From static `.rodata` inspection of `core/src/guard/sandbox/linux.rs`:
- **Namespaces & Session**: `--unshare-user`, `--unshare-pid`, `--unshare-net`, `--new-session`.
- **Mount Primitives**: `--ro-bind`, `--ro-bind-try`, `--bind`, `--bind-try`, `--dev`, `--proc /proc`, `--tmpfs`.
- **Observed System / Resolver / Toolchain Paths**:
  - DNS & networking metadata (ro): `/run/systemd/resolve`, `/run/NetworkManager`.
  - TLS CA certificates (ro): `/etc/ssl/certs`, `/etc/pki/tls/certs/ca-bundle.crt`.
  - System & package-manager binary directories (ro): `/usr/sbin`, `/usr/local`, `/usr/libexec`, `/snap`, `/home/linuxbrew`, `/sbin`.
  - Writable mounts: Task Git worktree (`--bind`) and ephemeral `--tmpfs` for `/tmp`.

### 2.2 Ubuntu 24.04+ AppArmor `userns` Profile
Observed verbatim in `/usr/share/openhq/apparmor-bwrap` (`ev_5c82a1ddc57612b90fce8782836401609321d7308081d0eccc2c23f867acc8c5`):
```apparmor
abi <abi/4.0>,
include <tunables/global>

profile bwrap /usr/bin/bwrap flags=(unconfined) {
  userns,
  include if exists <local/bwrap>
}
```
- **Remediation Flow**: When Ubuntu's `kernel.apparmor_restrict_unprivileged_userns=1` blocks `bwrap`, ZysQ detects the failure on preflight and guides the user to run:
  `sudo cp /usr/share/zysq/apparmor-bwrap /etc/apparmor.d/bwrap && sudo systemctl reload apparmor`.

---

## 3. Host-Brokered Tool Execution via `socat`

### 3.1 Observed Wrapper Script
Inside the sandbox, a generated shell wrapper normalizes agent tool invocations (`__grok_user_cmd`, `__cursor_command`, `COMMAND_EXIT_CODE=`), drains fd 3 (`cat <&3`) if present, and forwards the request over a Unix domain socket mounted at `/in/s`:
```sh
if [[ $* == *__grok_user_cmd* || $* == *__cursor_command* || $* == *COMMAND_EXIT_CODE=* ]]; then
  cmd=${@: -1}
  [[ $* == *'__grok_user_cmd <&5'* || $* == *__cursor_command* ]] && IFS= read -r -d '' -u 5 cmd
  [[ $* == *'cat <&3'* ]] && /usr/bin/cat <&3 >/dev/null
  set -- -c "$cmd"
fi
printf '%s\0' $$ "$PWD" $# "$@" | /usr/bin/socat -t 0 'STDIN,ignoreeof!!STDOUT' 'UNIX-CONNECT:<sandbox_dir>/in/s' || exit 126
code=$(<"<sandbox_dir>/in/codes/$$") || exit 126
exit "$code"
```
- **Wire Format (Observed)**: NUL-delimited (`\0`) record: `[PID, PWD, ARGC, ARGV[0], ARGV[1], ...]`.
- **Exit Code Handoff (Observed)**: Host writes the exit status to `<sandbox_dir>/in/codes/<pid>`.

### 3.2 Clean-Room ZysQ Improvement (Addressing `unk_aa2bdddb...`)
To eliminate PID-reuse races and temp-file cleanup edge cases in ZysQ:
- Use a **monotonic request ID or length-prefixed JSON/binary frame** over the Unix socket (`{ req_id, pid, cwd, argv }`) returning `{ exit_code }` on a dedicated control/trailer frame (or keeping `/in/codes/<req_id>` scoped per invocation).

---

## 4. Environment & Git Credential Neutralization

Observed environment scrubbing & Git isolation variables:
- `GIT_CONFIG_GLOBAL=/dev/null` — ignores user `~/.gitconfig`.
- `GIT_TERMINAL_PROMPT=0` — prevents interactive credential prompts.
- `credential.https://github.com.helper=!` — disables host GitHub credential helpers inside agent sandboxes.
- `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` & `shell_environment_policy.exclude` — strips host API keys/secrets from child shell environments.
- `OPENCODE_DISABLE_*`, `MUSE_NO_AUTO_UPDATE=1`, `GH_PROMPT_DISABLED`, `GH_NO_UPDATE_NOTIFIER` — prevents background auto-updaters and interactive prompts inside sandboxes.

---

## 5. HTTP/HTTPS CONNECT Allowlist Proxy

With `--unshare-net` active, agents have no direct network interface. Observed proxy behavior:
- **Env Injection**: `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY=localhost,127.0.0.1`, plus `CODEX_NETWORK_ALLOW_LOCAL_BINDING`.
- **Observed HTTP Responses**: `HTTP/1.1 200 OK` (allowed CONNECT tunnel), `HTTP/1.1 403 Forbidden` (blocked host), `HTTP/1.1 502 Bad Gateway` (upstream failure).
- **Observed Default Allowlisted Domains**:
  - Rust: `crates.io`, `index.crates.io`, `static.crates.io`
  - Node.js: `registry.npmjs.org`, `registry.yarnpkg.com`
  - Python: `pypi.org`, `files.pythonhosted.org`
  - Go: `proxy.golang.org`, `sum.golang.org`
  - Git / Fonts: `github.com`, `fonts.googleapis.com`, `fonts.gstatic.com`
- **ZysQ Design**: Implement a pure-Rust `tokio` HTTP CONNECT proxy in `zysq-core::guard::proxy` with per-project / global user-editable domain allowlists and live blocked-domain audit logs.

---

## 6. In-Sandbox Output Shortener (Perl Wrapper → Rust Filter)

Observed `/usr/bin/perl` wrapper embedded in `.rodata`:
- **Budget Constants**: `$MOST = 8000`, `$HEAD = 1200`, `$FOUND = 2500`, `$END = 2500` bytes.
- **Direct-Exec Bypass**: Read/search commands (`cat`, `head`, `tail`, `less`, `nl`, `sed`, `grep`, `egrep`, `rg`, `awk`, `jq`, `diff`, `git`, `curl`, `ls`, `find`, `tree`) bypass truncation via `exec` so file reads are never corrupted.
- **Full-Output Spill**: Long outputs are written in full to a `0600` file (`$TMPDIR/openhq-out-<pid>-<timestamp>`), while stdout/stderr returns the first `1200B` + matched error lines (`2500B`) + last `2500B` + path to the full log.
- **ZysQ Design**: Re-implement this exact algorithm directly in Rust inside `zysq-core` (removing the Perl runtime dependency).

---

## 7. Headless Chromium Preview & PDF Sandbox

Observed Chromium invocation flags for isolated HTML-to-PDF rendering and headless preview:
```text
--headless --no-first-run --no-default-browser-check
--disable-extensions --disable-sync --disable-background-networking --disable-component-update
--mute-audio --hide-scrollbars
--host-resolver-rules=MAP * ~NOTFOUND , EXCLUDE localhost , EXCLUDE 127.0.0.1 , EXCLUDE fonts.googleapis.com , EXCLUDE fonts.gstatic.com
--no-proxy-server --force-webrtc-ip-handling-policy=disable_non_proxied_udp
--no-pdf-header-footer --virtual-time-budget=10000
```

---

## 8. Pre-PR Secret Scanner (`secrets.rs` — 14 Observed Rules)

Every diff is scanned before PR creation or GitHub push. Observed detection rules:

| # | Provider / Type | Observed Regex / Pattern |
| :--- | :--- | :--- |
| 1 | **Anthropic** | `\bsk-ant-[\w-]{20,}` |
| 2 | **OpenAI** | `\bsk-(?:proj-\|svcacct-)?[A-Za-z0-9_-]{32,}` |
| 3 | **Stripe** | `\b[rs]k_live_[A-Za-z0-9]{16,}` |
| 4 | **GitHub** | `\b(?:gh[pousr]_[A-Za-z0-9]{36,}\|github_pat_\w{40,})` |
| 5 | **GitLab** | `\bglpat-[\w-]{20,}` |
| 6 | **npm** | `\bnpm_[A-Za-z0-9]{36}\b` |
| 7 | **AWS** | `\b(?:AKIA\|ASIA)[A-Z0-9]{16}\b` |
| 8 | **Google API** | `\bAIza[\w-]{35}` |
| 9 | **Slack** | `\bxox[abeoprs]-[A-Za-z0-9-]{10,}` |
| 10 | **Telegram Bot** | `\b\d{8,10}:[A-Za-z0-9_-]{35}\b` |
| 11 | **SendGrid** | `\bSG\.[\w-]{16,}\.[\w-]{16,}` |
| 12 | **xAI** | `\bxai-[A-Za-z0-9]{40,}` |
| 13 | **URL Basic Auth** | `\b[a-z][a-z0-9+]*://[^\s:/@'"]+:([^\s/@'"]{4,})@[\w.-]+` |
| 14 | **Generic Assignment** | `(?i)(?:passw(?:or)?d\|passphrase\|secret\|api_?-?key...)` |

- **Blocked Sensitive Filenames**: `.env*`, `*.keystore`, `id_rsa`, `id_ed25519`, `id_dsa`.
- **False-Positive Exclusions**: `example`, `sample`, `change-me`, `change_me`, `placeholder`, `${...}`, `process.env.*`.
