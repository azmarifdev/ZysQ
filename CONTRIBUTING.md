# Contributing to ZysQ

Thank you for contributing to **ZysQ**! We follow a clean, real-world **trunk-based Git workflow** so `main` stays deployable and every change is easy to review.

## Branching & Workflow

1. **Always branch from `main`**:
   - Vertical roadmap slices: `slice/<n>-<short-name>` (e.g., `slice/0-foundation`, `slice/1-providers`)
   - Features: `feat/<topic>`
   - Bug fixes: `fix/<topic>`
   - Documentation: `docs/<topic>`
   - Maintenance / CI: `chore/<topic>`
2. **Keep commits focused** using [Conventional Commits](https://www.conventionalcommits.org/):
   - `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `ci:`, `chore:`
3. **Open a Pull Request** targeting `main` using the PR template.
4. **CI & Review**: Ensure all CI checks (`repo-hygiene`, and `rust-check` / `frontend-check` once initialized) pass before **Squash and merge**. Merged branches are automatically deleted.

## Local Checks (Once Phase 2 Code Exists)

```bash
# Rust workspace
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace

# Frontend
pnpm typecheck
pnpm build
```
