# ADR-001: Go with a stdlib-first dependency policy

Status: Accepted (user-approved language choice, 2026-07-10)

## Context

worklog is a security-sensitive local CLI for public OSS release: it parses
private files (shell history, agent logs), promises "no external network
I/O", and will be implemented largely by delegated lower-capability agents.
The user selected Go over Rust/TypeScript/Python.

## Decision

- Implementation language: **Go** (minimum toolchain 1.23).
- **Standard library first.** The only third-party module allowed in v1 is
  `github.com/BurntSushi/toml` (config parsing).
- CLI flags: stdlib `flag` with per-subcommand FlagSets (no cobra).
  Templates: `text/template`. HTTP: `net/http`. JSON: `encoding/json`.
- Any new dependency requires a new ADR stating why the stdlib cannot serve.

## Consequences

- Single static binary; easy audit of the no-network invariant (a tiny
  dependency graph makes `grep`-level import auditing meaningful, enforced by
  `scripts/check_net_imports.sh` in CI).
- Minimal npm/cargo-style supply-chain exposure; `govulncheck` + `go.sum`
  pinning cover the remaining surface.
- Some conveniences (cobra help formatting, TUI-grade output) are given up;
  acceptable for a report generator.
- TOML chosen over JSON/YAML for the config: comments + human editing, one
  small dependency, no YAML parser complexity.

## Alternatives considered

- **Rust**: strongest guarantees, higher implementation/review cost for the
  delegated-agent workflow.
- **TypeScript/Node**: fastest iteration, but runtime dependency and npm
  supply-chain risk contradict the audit story.
- **Python**: distribution weight (pipx/venv) hurts OSS adoption for a CLI.
