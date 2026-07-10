# Research: local LLM endpoints (OpenAI-compatible API)

Status: based on stable, widely documented behavior of the three major local
LLM runtimes as of mid-2026. To be re-verified against current docs when the
LLM client issue (23) is implemented — marked as a validation step there.

## Why OpenAI-compatible chat completions

All three mainstream local runtimes expose the same HTTP surface, so one
client covers all of them:

| Runtime | Default listen address | OpenAI-compatible base path |
|---|---|---|
| Ollama | `127.0.0.1:11434` | `http://127.0.0.1:11434/v1` |
| LM Studio | `127.0.0.1:1234` | `http://127.0.0.1:1234/v1` |
| llama.cpp (`llama-server`) | `127.0.0.1:8080` | `http://127.0.0.1:8080/v1` |

All bind to loopback **by default**, which matches worklog's network
invariant. worklog's default endpoint is Ollama's
(`http://127.0.0.1:11434/v1`) because it is the most common runtime.

## Endpoints used by worklog

1. `POST {base}/chat/completions` — the only call used for generation.
   Request (subset): `{"model": "...", "messages": [{"role":"system"|"user","content":"..."}], "temperature": 0.2, "stream": false}`.
   Response (subset): `choices[0].message.content` (string), `usage` (optional).
2. `GET {base}/models` — used **only** by `worklog doctor` to verify
   reachability and list available model ids (`data[].id`).

Streaming is deliberately not used in v1 (simpler client, simpler timeout
semantics, no SSE parsing).

## Authentication

- Ollama / llama.cpp: no auth by default.
- LM Studio: optionally requires a bearer token; some builds accept any token.
- Client rule: if `llm.api_key` is set in config, send
  `Authorization: Bearer <value>`; otherwise send no auth header. The value is
  user-managed config; worklog never generates or stores credentials itself.

## Compatibility hazards

| Hazard | Client rule |
|---|---|
| Model not loaded / not pulled → 404 or 400 with JSON error body | Surface the server's error message in the warning; never retry-loop |
| Cold model load can take tens of seconds on first request | Single overall request timeout from config (default 120s); no retries on timeout |
| Some servers ignore `temperature`/`max_tokens` | Best-effort; do not depend on them for correctness |
| Some servers return non-JSON on error (HTML, plain text) | Tolerant error path: cap body read (64 KiB), include first line in warning |
| `content` may be empty or whitespace | Treat as LLM failure → deterministic fallback |
| Response may contain ANSI/control chars or markdown that breaks layout | Sanitize: strip control chars, cap length, treat as untrusted text |
| Local proxies (`HTTP_PROXY` env) would reroute loopback traffic | Transport sets `Proxy: nil` — proxy env vars are ignored by design |
| DNS names that resolve to non-loopback (e.g. `localhost` poisoning, or user pasting a remote URL) | Custom dialer verifies every resolved IP `IsLoopback()`; otherwise refuse with a hard error. Only `http`/`https` schemes allowed; explicit host required, port optional (scheme default applies) — see DESIGN §5 |

## Context budget

Local models commonly run with 4k–32k token contexts. worklog cannot know the
loaded context size, so it budgets conservatively by characters:
`llm.max_input_chars` (default 24000 ≈ 6–8k tokens) applied by the prompt
builder with per-section truncation priorities (commits > agent sessions >
shell commands). Truncation is annotated in the prompt so the model knows data
was elided.
