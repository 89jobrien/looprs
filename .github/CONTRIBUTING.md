# Contributing

Thanks for your interest in contributing. For the full contributor guide
(coding rules, required gates), see the [root CONTRIBUTING.md](../CONTRIBUTING.md)
and [AGENTS.md](../AGENTS.md).

## Setup

- Rust stable toolchain (edition 2024)
- `cargo-nextest` for running tests (or use `cargo test`)
- Nushell (`nu` on PATH — parts of the test suite shell out to it)
- `protoc` (protobuf compiler, required by the `baml` build script)

## Before opening a PR

CI must be green. At minimum, run:

```bash
cargo fmt --all
cargo clippy --workspace --all-targets -- -D warnings
cargo nextest run --workspace   # or: cargo test --workspace
```

Where this repo uses `taskit`, prefer `taskit check fmt`, `taskit check lint`,
and `taskit check quick` for the format, lint, and compile/test gates. CI
additionally runs `cargo deny` (dependency-policy) and protocol-drift checks;
see `.github/workflows/ci.yml` for the full gate list.

## Commits

Use Conventional Commits, e.g. `feat:`, `fix:`, `refactor:`, `chore:`,
`docs:`. Keep commits focused; one concern per commit.

## Issues

Use the issue templates (bug report / feature request / refactor). For
security vulnerabilities, follow `SECURITY.md` instead — do not open a
public issue.
