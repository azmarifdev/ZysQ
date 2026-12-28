# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in **ZysQ** (especially regarding `bubblewrap` sandbox escapes, `socat` broker bypasses, HTTP proxy allowlist bypasses, or secret leakage):

- **Do not** open a public GitHub issue with exploit details.
- Report it privately via **GitHub Security Advisories** (`Security > Advisories > Report a vulnerability` on `zysbyte/ZysQ`) or contact the maintainer directly.

## Sandbox Security Model

ZysQ isolates autonomous agent execution using:
1. Linux `bubblewrap` (`--unshare-user`, `--unshare-pid`, `--unshare-net`, `--new-session`) scoped to a task-specific Git worktree.
2. Host-brokered command mediation over a `socat` Unix socket.
3. Explicit HTTP CONNECT domain allowlist proxy.
4. Pre-PR 14-rule secret scanning.

For full architectural details, see [docs/SANDBOX.md](docs/SANDBOX.md).
