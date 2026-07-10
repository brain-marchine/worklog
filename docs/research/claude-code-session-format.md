# Research: Claude Code session log format

Status: verified by read-only inspection of a live `~/.claude` directory
(Claude Code CLI, 2026-07) plus public community documentation. The format is
**unofficial and version-dependent**; the parser must be tolerant by design.
No user data values are reproduced here; only structure.

## Layout

```
~/.claude/
  projects/
    <encoded-project-path>/          # cwd with '/' and '.' replaced by '-'
      <session-uuid>.jsonl           # one file per session
  history.jsonl                      # global prompt history (auxiliary)
```

- `<encoded-project-path>` example: `/Users/alice/dev/foo` →
  `-Users-alice-dev-foo`. The encoding is lossy (both `/` and `.` map to
  `-`), so the **`cwd` field inside the JSONL lines is authoritative** for
  project attribution, not the directory name.
- A machine can accumulate hundreds of project directories and thousands of
  session files. Discovery must prefilter by file mtime before parsing.

## Session file: one JSON object per line

Observed line `type` values (open set — unknown types MUST be skipped
silently, not errored): `user`, `assistant`, `system`, `summary`,
`attachment`, `queue-operation`, `last-prompt`, `progress`, plus others that
appear across CLI versions.

### Fields observed on `user` / `assistant` lines

| Field | Type | Use in worklog |
|---|---|---|
| `type` | string | `"user"` / `"assistant"` message counting |
| `timestamp` | string, ISO 8601 with timezone | session start/end, date filtering |
| `sessionId` | string (uuid) | session identity (also the filename stem) |
| `cwd` | string | project attribution (authoritative) |
| `gitBranch` | string | metadata |
| `version` | string | CLI version, metadata / drift detection |
| `isSidechain` | bool | `true` = subagent traffic; excluded from user message counts, counted separately |
| `message` | object | `message.role`, `message.content` (string OR array of content blocks) |
| `uuid`, `parentUuid` | string | ignored in v1 |
| `userType` | string | observed `"external"`; keep as metadata, semantics unconfirmed |

### `summary` lines

`{"type":"summary","summary":"<generated title>","leafUuid":"..."}` — appears
in some files (often newer sessions or after compaction). When present, the
**latest** `summary` line is the best human-readable session title.

### `message.content` shapes (both exist)

1. String: `"content": "fix the bug in ..."`.
2. Array of blocks: `"content": [{"type":"text","text":"..."}, {"type":"tool_use",...}, ...]`.

Title extraction rule (only when `include_prompts = true`): first `user` line
whose content yields non-empty text after trimming; take the first line, cap
at 120 chars, strip control characters, pass through redaction. Content
blocks: concatenate `text` fields of `type == "text"` blocks only.

## `~/.claude/history.jsonl` (auxiliary, not used in v1)

One line per submitted prompt: `{display, pastedContents, project, sessionId, timestamp}`.
Considered as a lighter-weight alternative source; rejected for v1 because it
lacks session span/counts and duplicates what session files provide. Recorded
here so v2 can revisit.

## Session-to-event mapping (v1)

One `Event` of kind `agent-session` per session file that has ≥1
user/assistant line with `timestamp` inside the report range (a session
spanning midnight is included in both days, with `Start`/`End` clamped for
display; counts are computed only from in-range lines):

- `Start` / `End`: min/max in-range line timestamps.
- `Project`: modal (most frequent) `cwd` of in-range lines, emitted as the
  **raw path** — canonical project-key normalization (repo basename under
  git roots, else tilde-abbreviated path) happens later in aggregation
  (DESIGN §6.2); providers never normalize.
- `Ref`: `sessionId`.
- `Title`: latest `summary` line if any; else first user prompt line (only if
  `include_prompts = true`); else `"<agent> session <short-id>"`.
- `Meta`: `agent=claude-code`, `user_messages`, `assistant_messages`,
  `sidechain_messages`, `git_branch` (modal), `cli_version`.

## Robustness rules (mandatory)

| Hazard | Rule |
|---|---|
| Unofficial schema, drifts across versions | Decode into permissive structs; missing fields → zero values; unknown `type` → skip |
| Malformed / truncated lines (live writes) | Skip line, increment `malformed_lines`; warn if > 20% of lines in a file |
| Huge lines (pasted images/base64 in content) | Cap line length (default 4 MiB); skip oversized lines with count |
| Huge files | Stream line-by-line; never load whole file |
| Adversarial content (ANSI escapes, fake secrets, prompt-injection text) | Content is untrusted data: control-char strip + redaction + never interpolated into shell/template code |
| Hundreds of files | mtime prefilter: only parse files with mtime ≥ range.start − 48h (a session file's mtime is its last write) and file birth/first-line check inside parser |
| Sidechain/automation noise | `isSidechain` counted separately; heavier automation filtering is a known unknown for v1 |

## Explicit non-assumptions

- Do not assume the directory-name encoding is reversible.
- Do not assume every file has a `summary` line.
- Do not assume `message.content` is always a string.
- Do not assume lines are time-ordered within a file (append order is usual
  but compaction/rewrites are possible) — compute min/max, do not take
  first/last line.
