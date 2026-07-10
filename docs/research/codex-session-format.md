# Research: Codex CLI session log format

Status: verified by read-only inspection of a live `~/.codex` directory
(codex-cli 0.141.0, 2026-07). The format is **unofficial and
version-dependent**; the parser must be tolerant by design. No user data
values are reproduced here; only structure.

## Layout

```
~/.codex/
  sessions/
    YYYY/MM/DD/                      # date sharding by session start (local date)
      rollout-<ISO-ts>-<uuid>.jsonl  # one file per session ("rollout")
  archived_sessions/                 # same shape, archived (v1: opt-in via config)
  session_index.jsonl                # {id, thread_name, updated_at} — session titles
  history.jsonl                      # {session_id, text, ts} — global prompt history
```

The date sharding enables cheap discovery: for a report range, list only the
matching `YYYY/MM/DD` directories, ±1 day to catch midnight-spanning sessions.
Fallback when the layout does not match (future versions): recursive walk of
`sessions/` with an mtime prefilter, capped depth 4.

## Session file: one JSON object per line

Envelope: `{"timestamp": "<ISO 8601>", "type": "<line-type>", "payload": {...}}`.

Observed line types (open set — skip unknown types):

| `type` | Meaning | Used |
|---|---|---|
| `session_meta` | first line; session identity | yes |
| `turn_context` | per-turn model/config context | metadata only |
| `response_item` | model/tool traffic | no (counting only) |
| `event_msg` | lifecycle + chat events | yes |

### `session_meta.payload` observed fields

`id` (session uuid), `timestamp`, `cwd`, `cli_version`, `originator`
(e.g. distinguishes interactive vs automated invocations), `source`,
`thread_source`, `model_provider`, `base_instructions` (may be large —
ignore).

### `event_msg.payload.type` observed values

| value | Use |
|---|---|
| `user_message` | count; title candidate (`payload.message` text) when `include_prompts = true` |
| `agent_message` | count |
| `task_started` / `task_complete` | task segmentation → `tasks` count |
| `token_count` | ignore in v1 (shape unconfirmed across versions) |

## `session_index.jsonl` (title source)

`{"id": "<session-uuid>", "thread_name": "<human title>", "updated_at": "..."}`
— maps session id to a human-readable thread name. v1 uses it as the primary
title source: build an in-memory `id → thread_name` map (single streaming
pass, tolerant) and fall back per-session to first user message (opt-in) or
`"codex session <short-id>"`.

## Session-to-event mapping (v1)

One `Event` of kind `agent-session` per rollout file with ≥1 in-range line:

- `Start` / `End`: min/max in-range line `timestamp`.
- `Project`: `session_meta.payload.cwd`, emitted as the **raw path** —
  canonical project-key normalization happens later in aggregation
  (DESIGN §6.2); providers never normalize.
- `Ref`: `session_meta.payload.id` (fallback: uuid from filename).
- `Title`: `session_index` thread_name → first `user_message` (only if
  `include_prompts = true`) → `"codex session <short-id>"`.
- `Meta`: `agent=codex`, `user_messages`, `agent_messages`, `tasks`,
  `originator`, `cli_version`.

## Filtering automation noise

Machines running Codex-based automation (cron jobs, orchestrators) accumulate
many non-interactive sessions. `session_meta.payload.originator` is the only
observed discriminator. v1 config:

```toml
[sources.codex]
exclude_originators = []   # exact-match strings; empty = include everything
```

Effectiveness of `originator` as a noise filter is a **known unknown**;
`worklog sources` must print per-originator counts so users can decide what to
exclude.

## Robustness rules (mandatory)

Identical to the Claude Code parser rules (tolerant decode, skip unknown
types, skip malformed lines with counters, line cap 4 MiB, streaming reads,
control-char strip + redaction downstream, mtime/date-dir prefilter). One
addition: `session_meta` may be missing (truncated file) — then derive
`Ref`/start time from the filename (`rollout-<ISO-ts>-<uuid>.jsonl`) and use
modal `cwd` from `turn_context.payload.cwd` when present; else
`Project = ""`.

## Explicit non-assumptions

- Do not assume `sessions/YYYY/MM/DD` layout survives future versions
  (fallback walk required).
- Do not assume `token_count` payload shape; ignore it.
- Do not assume `session_index.jsonl` contains every session.
- Do not parse the SQLite databases (`*.sqlite`) in `~/.codex` — out of scope
  for v1 (read-only file parsing only, no DB drivers, no lock risk).
