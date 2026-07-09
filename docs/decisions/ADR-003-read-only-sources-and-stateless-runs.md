# ADR-003: Read-only source access and stateless runs

Status: Accepted (user requirement, 2026-07-10)

## Context

The user's second core requirement: source files are read, never written
("各種ファイルは読み取りしかしないこと"). Sources include live files (a
running shell appends to `~/.zsh_history`; agent CLIs append to session
JSONL; git repos are in active use). Naive implementations can violate
read-only in non-obvious ways: `git status` refreshes the index, opening
SQLite files creates `-wal`/`-shm` files, incremental scanners keep state.

## Decision

1. **Invariant I2**: all source access is read-only. Concretely:
   - files opened `O_RDONLY`; no locks taken; torn tails tolerated;
   - git invoked only with read-only subcommands (`log`, `rev-parse`) plus
     `--no-optional-locks` and `GIT_OPTIONAL_LOCKS=0`; `git status` is
     forbidden in the codebase;
   - SQLite databases (e.g. `~/.codex/*.sqlite`) are **not opened at all**
     (driverless read is unsafe; drivers create sidecar files);
   - symlinked directories are not followed during discovery walks.
2. **Invariant I3 / stateless v1**: no cache, no state directory, no log
   files. Each run scans fresh. Writes are limited to (a) the explicit output
   target, (b) the config file written by `worklog init`.
3. Reporting uncommitted changes is a v1 non-goal because it would require
   `git status`/`diff` against the worktree with index-refresh risk.

## Consequences

- A full run is verifiable: E2E test hashes the fixture HOME tree before and
  after and asserts zero modifications.
- Re-scans cost more than incremental state would, but v1 data volumes
  (one day of history/logs, date-sharded Codex dirs, mtime prefilters) keep
  runs comfortably fast; incremental state is a v2 option with its own
  security review.
- Some data is out of reach (SQLite-only Codex metadata); acceptable — JSONL
  covers the needed facts.

## Alternatives considered

- go-git (pure-Go read) instead of the git binary: attractive (no exec) but a
  large dependency contradicting ADR-001; revisit if exec proves brittle.
- State file for "since last report": deferred; contradicts stateless v1 and
  adds a write surface.
