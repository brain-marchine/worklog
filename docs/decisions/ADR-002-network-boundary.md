# ADR-002: Zero external network; loopback-only LLM endpoint

Status: Accepted (user requirement + user-approved connectivity choice,
2026-07-10)

## Context

The user's core requirement: the tool must never communicate externally
("必ずローカルで外部通信しない"). The user also chose to include local-LLM
summarization in v1, connecting via an OpenAI-compatible API (Ollama,
LM Studio, llama.cpp server) — which is HTTP, i.e. technically "network".

## Decision

1. **Invariant I1**: the process performs no network I/O except HTTP(S) to a
   **loopback** address for the optional LLM feature.
2. Loopback is enforced **at dial time, per resolved IP** (`net.IP.IsLoopback`
   for every address the hostname resolves to), not by string-matching the
   URL. A custom `http.Transport` sets `Proxy: nil` (proxy env vars ignored)
   and denies all redirects.
3. Non-loopback endpoints are a **hard unsupported case in v1** — no config
   escape hatch, no `--allow-remote` flag. Requests are refused with
   `ErrNonLoopbackBlocked`; report generation falls back to deterministic
   rendering.
4. Only `internal/llm` may import `net`/`net/http`; CI enforces the import
   boundary (`scripts/check_net_imports.sh`).
5. No telemetry, no update checks, no crash reporting — ever (documented in
   README + SECURITY.md).

## Consequences

- The privacy claim is testable and reviewable: unit tests attack the dialer
  with public IPs, private-range IPs, and hostnames resolving to them; E2E
  runs prove `HTTP_PROXY` is ignored.
- Users with LLMs on another machine (LAN) are not served in v1. Relaxing
  this (e.g. explicit allowlist of private addresses) would be a new ADR and
  a loud, opt-in flag — deliberately deferred.
- The "browser search enrichment" idea the user floated is confirmed as an
  extension-level v2+ concept that must not weaken the v1 core invariant.

## Alternatives considered

- Subprocess llama.cpp execution (zero sockets): strongest isolation but poor
  model management UX and heavy integration burden.
- Ollama-native API only: narrower compatibility for the same risk profile.
