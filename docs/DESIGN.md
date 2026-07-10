# worklog — v1 Design

Status: v1 design, approved requirements baseline (2026-07-10).
Owner: design by Fable (requirements manager); implementation delegated via
`docs/issues/*.md`.
Canonical: this file is the source of truth for v1 behavior. GitHub Issues are
derived artifacts of `docs/ISSUE_PLAN.md` + `docs/issues/*.md`.

---

## 1. Product definition

`worklog` is a **local-only, read-only CLI** that generates a daily work
report (日報) and a standup report from activity traces already present on the
machine:

- zsh command history,
- git commit history across local repositories,
- AI coding agent session logs (Claude Code, Codex CLI).

Reports are rendered as Markdown to stdout (default) or to a file. An
**optional local LLM** (OpenAI-compatible endpoint on loopback) turns the
deterministic facts into a natural-language narrative; when the LLM is
unavailable or disabled, the deterministic report is the complete product, not
a degraded one.

Written in Go, distributed as a single static binary, intended for public
open-source release.

### 1.1 Requirements baseline (user-approved 2026-07-10)

| Topic | Decision |
|---|---|
| Summarization | Local LLM shipped in v1, **opt-in via config** (`llm.enabled`, default false — per the approved "オプトイン" wording); deterministic rendering is the base and fallback |
| Sources (v1) | zsh history + git + Claude Code + Codex CLI; other agents = extension interface only |
| LLM connectivity | OpenAI-compatible API, **loopback-only, enforced in code**; non-loopback unsupported in v1 |
| Report types | `daily` + `standup` |
| Output | stdout default; optional file output |
| Secrets | Redaction ON by default, applied before rendering and before any data reaches the LLM; agent sessions contribute metadata by default, raw prompts opt-in |
| Language | Go; minimal dependencies |
| Report languages | Japanese and English templates in v1 |

### 1.2 Hard product invariants

These are non-negotiable properties. Every issue that touches them carries
matching acceptance criteria; CI enforces them where mechanically possible.

- **I1 — No external network I/O.** The process never opens a network
  connection to a non-loopback address. The only network feature is the local
  LLM client, restricted to loopback by a custom dialer. Proxy environment
  variables are ignored. No telemetry, no update checks, no DNS lookups
  except for the LLM endpoint host (whose resolved IPs must all be loopback).
- **I2 — Sources are read-only.** Files and directories being read are never
  created, modified, locked, or deleted. Git is invoked only with read-only
  commands and `--no-optional-locks` (plus `GIT_OPTIONAL_LOCKS=0`). No
  `git status` (it may refresh the index). Files are opened `O_RDONLY`.
- **I3 — Writes are confined** to (a) an explicit user-given output path or
  the configured output directory, (b) the worklog config file written by
  `worklog init` only. v1 keeps **no state, no cache, no log files**.
- **I4 — Redaction by default.** Secret masking is applied to all source
  content before aggregation, rendering, and LLM submission. Disabling it
  requires an explicit flag/config and prints a warning banner.
- **I5 — Untrusted input discipline.** All source file content is untrusted:
  parsers are tolerant (skip-and-count, never crash), bounded (line/file
  caps), and content is sanitized (control characters stripped) before it can
  reach a terminal, a file, or the LLM.

## 2. v1 scope

### 2.1 In scope

- Subcommands: `daily`, `standup`, `init`, `doctor`, `sources`, `version`.
- Sources: zsh (extended-format timestamps required for date filtering), git
  (multi-repo discovery + commit extraction), Claude Code sessions, Codex
  sessions.
- Redaction engine with built-in ruleset + user-extensible patterns.
- Deterministic Markdown rendering, Japanese + English templates.
- Optional loopback LLM narrative with graceful fallback.
- File output with safe-write semantics.
- macOS + Linux. CI on both.

### 2.2 v1 non-goals (explicit)

- Windows support.
- bash/fish history parsing.
- Web/browser enrichment ("browser search" extension idea) — recorded as a
  v2+ extension direction; v1 core must not depend on it.
- Custom user templates, HTML/PDF output.
- Incremental state, caching, daemon/watch mode, scheduling (use cron/launchd
  externally).
- Reporting uncommitted changes (`git status` conflicts with I2).
- Multi-machine aggregation.
- Plugin execution (subprocess source providers) — interface boundary is
  designed (§6.1) but no dynamic loading/exec ships in v1.
- Holiday-calendar awareness for standup (weekend skip only).
- Auto-detected "blockers" content (placeholder section + optional LLM
  suggestions only).

### 2.3 Deferred v2 ideas

Weekly/monthly rollups; bash/fish; Gemini CLI and other agents; subprocess
plugin protocol for third-party sources; template overrides; Obsidian
frontmatter/properties mode; entropy-based redaction; holiday calendars;
Homebrew tap; signed releases (Sigstore); `~/.claude/history.jsonl` and
`~/.codex/history.jsonl` as lightweight prompt sources; browser-search
enrichment as an optional, clearly network-labeled extension.

## 3. Architecture overview

### 3.1 Pipeline

```
           +-----------+     +----------+     +--------+     +-----------+
 sources → | collect   | →   | sanitize | →   | redact | →   | aggregate |
 (parallel)| (Provider)|     | (bounds, |     | (rules)|     | (Report)  |
           +-----------+     |  ctrl-ch)|     +--------+     +-----------+
                             +----------+                          |
                                              +--------------------+
                                              ▼
                                   +---------------------+
                                   | render (determin.)  |
                                   |  ja/en templates    |
                                   +---------------------+
                                              |
                              (llm enabled?)  ▼
                                   +---------------------+   fail → fallback
                                   | llm narrative       | ────────────────┐
                                   | (loopback only)     |                 │
                                   +---------------------+                 │
                                              ▼                            ▼
                                   +---------------------+       deterministic
                                   | output (stdout/file)| ←──────  report
                                   +---------------------+
```

Key properties:

- Providers run concurrently with a per-source timeout; a failing source
  yields warnings, never a failed report.
- Redaction happens **before** aggregation so no unredacted string exists in
  the report model.
- The LLM writes only the narrative section; all tables/facts are always
  deterministic output. A hallucinating model cannot alter facts, only prose.

### 3.2 Module layout

```
cmd/worklog/main.go              # wiring only, no logic
internal/cli/                    # dispatch, flags, usage, exit codes
  cli.go daily.go standup.go init.go doctor.go sources.go version.go
internal/config/                 # TOML schema, defaults, load/validate
internal/timeutil/               # report range resolution (dates, tz, workdays)
internal/model/                  # Event, Report, Warning, enums
internal/sanitize/               # control-char strip, caps, markdown escape
internal/redact/                 # engine + built-in ruleset
internal/source/                 # Provider interface, registry, collector
  jsonlutil/                     # shared tolerant JSONL scanner
  zsh/                           # zsh history parser + provider
  gitsrc/                        # repo discovery + git log extraction
  claudecode/                    # Claude Code session provider
  codex/                         # Codex session provider
internal/aggregate/              # Report assembly, grouping, standup derivation
internal/render/                 # embedded templates (ja/en × daily/standup)
internal/llm/                    # loopback client + prompt builder + narrative
internal/output/                 # stdout/file writers, safe-write rules
internal/version/                # version metadata (ldflags)
```

Dependency rule (CI-enforced): only `internal/llm` may import `net/http`/
`net`; `os/exec` may be imported only by `internal/source/gitsrc`.

### 3.3 External dependencies policy

Standard library first. Allowed third-party modules in v1:

| Module | Why |
|---|---|
| `github.com/BurntSushi/toml` | config parsing; small, stable, no transitive deps |

Everything else (CLI flags, templates, HTTP, JSON) uses the standard library.
Adding a dependency requires an ADR. See ADR-001.

## 4. CLI specification

```
worklog <subcommand> [flags]

Subcommands:
  daily      Generate a daily work report
  standup    Generate a standup report (yesterday / today / blockers)
  init       Write a starter config file
  doctor     Diagnose configuration, sources, and LLM connectivity
  sources    List sources and per-source event counts for a date
  version    Print version information

Global flags (accepted by daily/standup/doctor/sources):
  --config PATH     Config file (default: $XDG_CONFIG_HOME/worklog/config.toml,
                    fallback ~/.config/worklog/config.toml)
  --date YYYY-MM-DD Report date (default: today in configured timezone)
  --lang ja|en      Report language (default: config, default ja)
  --verbose         Debug details to stderr
Flags for daily/standup:
  --out PATH        Write to file or directory (see §10); default stdout
  --save            Write into [output].directory from config
  --force           Allow overwriting an existing output file
  --no-llm          Skip LLM narrative for this run
  --redact on|off   Override redaction mode (off prints a warning banner)
  --source LIST     Comma-separated subset of enabled sources for this run
                    (e.g. --source git,codex)
Flags for init:
  --config PATH     Target path (default: the default config path)
  --force           Overwrite an existing config file
```

Exit codes: `0` success (including empty reports and degraded-source runs);
`1` runtime failure (e.g. output write failed); `2` usage/config error.
`doctor`: `0` all checks pass or warn, `1` at least one FAIL.

Notes:

- Flag parsing: standard library `flag` with one `FlagSet` per subcommand.
  Unknown subcommand → usage to stderr, exit 2.
- `--date` accepts only `YYYY-MM-DD`. `standup` interprets `--date` as "the
  standup happens on this morning" (see §9.2).
- All human-facing diagnostics go to **stderr**; only the report goes to
  stdout (pipe-safe). Exceptions: `doctor` and `sources` are diagnostic
  commands whose check/table output IS the product and goes to stdout, in
  English only (`--lang` parses but does not affect them; `--date` parses
  and is ignored by `doctor`).

## 5. Configuration

Location: `$XDG_CONFIG_HOME/worklog/config.toml`, fallback
`~/.config/worklog/config.toml`. Missing file = all defaults (zero-config
should produce a sensible report). Unknown keys → warning (typo detection),
not error. All relative/`~` paths are tilde-expanded; environment variable
expansion is NOT performed (predictability), except the zsh `HISTFILE`
special case below.

```toml
[general]
language = "ja"              # "ja" | "en"
timezone = ""                # IANA name; "" = system local time

[output]
directory = ""               # used by --save; must be set for --save to work

[sources]
enabled = ["zsh", "git", "claude-code", "codex"]

[sources.zsh]
history_file = ""            # "" → $HISTFILE if set, else ~/.zsh_history
exclude_patterns = []        # RE2 regexes; matching commands are dropped at parse time

[sources.git]
roots = ["~/dev"]            # scanned for repos (depth-limited walk)
max_depth = 3                # directory depth below each root
exclude_dirs = ["node_modules", ".cache", "vendor", "00_Archive"]
repos = []                   # explicit extra repo paths (bypass discovery)
authors = []                 # author emails counted as "me"; [] → global git config user.email

[sources.claude_code]
projects_dir = "~/.claude/projects"
include_prompts = false      # true → session titles may use first user prompt (redacted)

[sources.codex]
sessions_dir = "~/.codex/sessions"
session_index = "~/.codex/session_index.jsonl"
include_archived = false     # also scan ~/.codex/archived_sessions
archived_dir = "~/.codex/archived_sessions"
include_prompts = false
exclude_originators = []     # session_meta.originator exact matches to skip

[llm]
enabled = false              # opt-in: set true AND set model (see doctor)
endpoint = "http://127.0.0.1:11434/v1"   # loopback enforced regardless of value
model = ""                   # required when enabled; doctor lists available ids
api_key = ""                 # optional bearer for local servers that want one
timeout_seconds = 120
max_input_chars = 24000
max_output_chars = 4000
temperature = 0.2

[redaction]
mode = "on"                  # "on" | "off"
extra_patterns = []          # RE2 regexes, masked entirely
allowlist = []               # RE2 regexes; matches are exempted from masking

[standup]
previous_workday = true      # Monday standup looks back to Friday
```

Validation rules (exit 2 with all errors listed, not just the first):
`language ∈ {ja,en}`; `timezone` loadable via `time.LoadLocation` when set;
regexes compile as RE2; `llm.enabled && model == ""` → error advising
`worklog doctor` (this can only arise from an explicit config file — the
default is `enabled = false`, so zero-config runs always validate);
`llm.endpoint` must be `http`/`https` URL with explicit host (port optional;
scheme defaults apply);
numeric fields within sane bounds (`timeout_seconds` 1–600, `max_input_chars`
1000–1_000_000, `max_output_chars` 100–100_000, `temperature` 0–2,
`max_depth` 1–6). Loopback validation of the endpoint host happens both at
config validation (static check for obvious non-loopback hosts) and at dial
time (authoritative, per resolved IP).

## 6. Data model

### 6.1 Source provider boundary

```go
package source

type Provider interface {
    // ID returns the stable source identifier ("zsh", "git", ...).
    ID() model.SourceID
    // Collect returns events overlapping rng. It must honor ctx cancellation,
    // never write to disk, and return partial results with warnings rather
    // than failing wholesale where possible.
    Collect(ctx context.Context, rng timeutil.Range) ([]model.Event, []model.Warning, error)
}
```

Providers are constructed with their typed config at wiring time. The
collector runs all enabled providers concurrently (per-source timeout,
default 30s; on timeout: warning + zero events). This interface is the future
plugin boundary; v1 links all providers statically.

### 6.2 Event (canonical activity record)

```go
package model

type SourceID string // "zsh" | "git" | "claude-code" | "codex"
type EventKind string // "command" | "commit" | "agent-session"

type Event struct {
    Source  SourceID
    Kind    EventKind
    Start   time.Time         // required, non-zero
    End     time.Time         // zero for instantaneous events
    Project string            // normalized project key ("" = unattributed)
    Ref     string            // commit hash / session id / ""
    Title   string            // single line; sanitized + redacted upstream
    Body    string            // optional detail; sanitized + redacted
    Meta    map[string]string // source-specific, values sanitized + redacted
}
```

Project normalization: for git, the repository directory base name; for agent
sessions, the base name of `cwd` if it is under a configured git root or an
explicit repo path — matched by path prefix — else the full cleaned `cwd`
(tilde-abbreviated for display). Shell commands have `Project == ""` in v1.

### 6.3 Report model

```go
type Report struct {
    Kind      ReportKind      // "daily" | "standup"
    Date      string          // YYYY-MM-DD (report date)
    Range     timeutil.Range  // resolved instants
    Lang      string
    Projects  []ProjectActivity
    Shell     ShellActivity   // unattributed command groups
    Totals    Totals
    Narrative Narrative       // LLM output or empty
    Warnings  []Warning
    Gen       GenerationMeta  // version, sources used, llm model/none, redaction mode
    Standup   *StandupData    // standup only: yesterday/today buckets, blockers placeholder
}

type ProjectActivity struct {
    Name     string
    Commits  []Commit         // Hash(short), Subject, When, FilesChanged, Insertions, Deletions, Repo
    Sessions []AgentSession   // Agent, Title, Start, End, UserMsgs, AgentMsgs, Tasks, Ref
}

type ShellActivity struct {
    Groups []CommandGroup     // Head (first token+subcommand), Count, First, Last, Examples []string (≤3, redacted)
    Total  int
}
```

Deterministic ordering everywhere (stable output = testable output): projects
by activity score (`3*commits + 2*sessions`; shell commands are unattributed
in v1 and never contribute) descending, then name;
commits by time; sessions by start; command groups by count desc, then head.

## 7. Source specifications

Per-source parsing details live in `docs/research/*.md` (formats) and the
issue files (procedures). This section fixes the behavioral contract.

### 7.1 zsh (`internal/source/zsh`)

- History file resolution: config → `$HISTFILE` → `~/.zsh_history`.
- Supports simple and extended formats; **only extended-format entries
  (with epoch timestamps) are date-filterable**. A file with no extended
  entries yields 0 events + warning `zsh_no_timestamps` (doctor explains the
  fix: `setopt EXTENDED_HISTORY INC_APPEND_HISTORY`).
- Unmetafy → UTF-8 sanitize → multiline join → header parse → range filter →
  `exclude_patterns` drop → Event{Kind: command, Title: command line (first
  200 chars), Meta: duration}.
- Caps: 64 KiB/line, 128 MiB/file (stop + warn `zsh_file_truncated`).

### 7.2 git (`internal/source/gitsrc`)

Discovery:

- Walk each root to `max_depth`, skipping `exclude_dirs` by base name and all
  dot-directories except `.git` itself; symlinked directories are not
  followed (cycle prevention).
- A repo = directory containing `.git` (dir **or** file — worktrees have a
  `.git` file). Do not descend into a repo once found.
- Deduplicate worktrees: `git rev-parse --path-format=absolute --git-common-dir`
  per candidate; canonical repo key = parent of the common dir. One logical
  repo per common dir; project name = base name of the canonical work dir
  (for bare-ish edge cases fall back to common-dir parent name).
- Explicit `repos` entries join the same dedup pass.

Extraction (per canonical repo, one `git log` invocation):

- Invocation: `git --no-optional-locks -C <repo> log --all --no-merges
  --since=<start−48h ISO> --until=<end+48h ISO> --date=iso-strict
  --pretty=format:%H%x1f%an%x1f%ae%x1f%aI%x1f%s%x1e --shortstat`
  with env `GIT_OPTIONAL_LOCKS=0`, `GIT_TERMINAL_PROMPT=0`, `LC_ALL=C`,
  `GIT_CONFIG_PARAMETERS` unset. `os/exec` with argument slice — no shell.
- The ±48h widening exists because `--since/--until` filter committer date;
  precise filtering happens in Go on the **author date** (`%aI`), which is the
  "when the work happened" semantic (stable across rebases).
- Author filter in Go: case-insensitive exact match of `%ae` against
  `authors` (or the single global `user.email` when unset; if that is also
  empty → warning `git_no_author_identity`, source disabled for the run).
- Output parsing: records split on `0x1e`, fields on `0x1f`; `--shortstat`
  lines are associated with the preceding record; missing shortstat (empty
  commits) tolerated.
- Per-repo timeout 10s; repos failing to parse yield warning `git_repo_failed`
  (repo path, first stderr line) and are skipped.
- Event mapping: Kind `commit`, Start = author date, Project = repo name,
  Ref = short hash (12), Title = subject, Meta = `files`, `insertions`,
  `deletions`, `repo_path`.

### 7.3 Claude Code (`internal/source/claudecode`) — contract per research doc

mtime prefilter (± 48h of range), streaming tolerant JSONL, session assembly
(min/max in-range timestamps, modal cwd, sidechain counted separately),
title precedence: latest `summary` line → first user prompt (only when
`include_prompts`) → `claude-code session <short-id>`. Caps: 4 MiB/line.
Warnings: `claudecode_dir_missing`, `claudecode_malformed_lines` (>20% of a
file), `claudecode_file_skipped`.

### 7.4 Codex (`internal/source/codex`) — contract per research doc

Date-dir pruning (range days ±1) with recursive-walk fallback, session_index
title map, `event_msg` counting (`user_message`, `agent_message`,
`task_started`/`task_complete`), `exclude_originators`, optional archived dir.
Same caps/warnings pattern (`codex_*`).

## 8. Redaction (`internal/redact`)

Engine:

- `Redact(s string) (string, int)` — applies the ordered ruleset; returns the
  masked string and the number of maskings. Applied by the pipeline to every
  Event `Title`, `Body`, and `Meta` value, and re-applied by the LLM prompt
  builder to the final prompt as defense in depth.
- Replacement token: `[REDACTED:<rule>]`.
- Rule order: block rules (private key blocks) → specific token formats →
  contextual assignments/flags → URL userinfo. `allowlist` regexes exempt a
  match; `extra_patterns` run last, masking the entire match.
- Rules are RE2 (no backtracking DoS). Multiline block masking is bounded
  (max 100 lines per block).

Built-in ruleset (each with true/false-positive test corpus; ids are stable
public API for allowlisting):

| id | Targets |
|---|---|
| `private-key-block` | `-----BEGIN … PRIVATE KEY-----` blocks |
| `aws-access-key-id` | `\b(AKIA|ASIA)[0-9A-Z]{16}\b` |
| `github-token` | `\bgh[pousr]_[A-Za-z0-9]{36,255}\b`, `\bgithub_pat_[A-Za-z0-9_]{22,255}\b` |
| `slack-token` | `\bxox[baprs]-[A-Za-z0-9-]{10,}\b` |
| `google-api-key` | `\bAIza[0-9A-Za-z_-]{35}\b` |
| `openai-anthropic-key` | `\bsk-[A-Za-z0-9_-]{20,}\b` (covers `sk-ant-…`, `sk-proj-…`) |
| `jwt` | `\beyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{5,}\b` |
| `authorization-header` | `(?i)\bauthorization\s*:\s*(basic|bearer|token)\s+\S+` (value part) |
| `env-assignment` | `(?i)\b[A-Z0-9_]*(TOKEN|SECRET|PASSWORD|PASSWD|API_?KEY|CREDENTIALS?|PRIVATE_KEY)[A-Z0-9_]*\s*=\s*("[^"]*"|'[^']*'|\S+)` (value part; name kept) |
| `cli-secret-flag` | `(?i)(--?(password|passwd|token|secret|api-?key|access-?key|auth))([= ])("[^"]*"|'[^']*'|\S+)` (value part) |
| `url-userinfo` | `[a-zA-Z][a-zA-Z0-9+.-]*://[^/\s:@]+:[^@\s/]+@` (password part) |

Guarantees: git short hashes (12 hex) and commit subjects without secrets are
never masked by the built-in set (regression corpus enforces this). Entropy
heuristics are v2 (false-positive risk).

Redaction OFF (`--redact off` or config): stderr banner
`WARNING: redaction disabled — output may contain secrets` and
`Gen.RedactionMode = "off"` printed in the report footer.

## 9. Aggregation & report semantics

### 9.1 daily

- Range: `[00:00, 24:00)` of `--date` in the configured timezone.
- Sections (fixed order): Header (date, tz) → Summary line (totals) →
  Narrative (if any) → Per-project (commits table, sessions table) → Shell
  activity (top 20 groups) → Warnings → Generation footer.
- Empty day: all-zero totals render an explicit "no recorded activity"
  sentence (exit 0).

### 9.2 standup

- `--date D` = the morning the standup happens.
- Yesterday bucket: previous workday of `D` (Mon→Fri) when
  `standup.previous_workday`, else literal `D−1`. Full-day range.
- Today bucket: half-open `[00:00 of D, now)` when `D` is today; for a
  past/future `D` (retro-generation) the whole day of `D`.
- Blockers: static placeholder `- (none recorded — fill in manually)`; when
  the LLM narrative is enabled, model-suggested blockers render under
  `Suggested by local model:` and are visually marked as suggestions.
- Sections: Yesterday (per-project one-liners: `repo — N commits (subjects…);
  M agent sessions (titles…)`) → Today → Blockers → footer.

### 9.3 Totals & grouping rules

- Command grouping: head = first token; if head ∈ {git, npm, pnpm, yarn, go,
  cargo, docker, kubectl, make, brew, gh, uv, pip} and a second token exists,
  head = first two tokens. Consecutive duplicates collapse before grouping.
- Session dedup: by `Ref`; a session appearing in both live and archived
  Codex dirs counts once (live wins).
- Totals: commits, insertions, deletions, sessions, agent user-messages,
  commands, active span (earliest→latest event times).

## 10. Output (`internal/output`)

- stdout: report bytes only; everything else on stderr.
- `--out PATH`: if PATH exists as a directory OR ends with `/`, write
  `<date>-<kind>.md` inside it; otherwise treat as file path. `--save`: same
  naming inside `[output].directory` (error if unset).
- Safe-write rules: refuse existing target without `--force` (error lists the
  path); refuse target whose final component is a symlink (`Lstat`); create
  missing parent directories `0700` (directories worklog itself creates are
  re-verified via `Lstat` as real directories; pre-existing symlinked parent
  directories are honored as user intent); write `0600`; atomic `CreateTemp`
  in the target directory + `rename`; temp file removed on failure.
- Report content may contain personal data → conservative permissions are a
  product decision, documented in README.

## 11. LLM narrative (`internal/llm`)

### 11.1 Client

- Endpoint from config; path join → `POST {base}/chat/completions`,
  `GET {base}/models` (doctor only).
- **Loopback enforcement (I1):** custom `http.Transport` with
  `Proxy: nil` and a `DialContext` that resolves the host, verifies **every**
  resolved IP satisfies `IsLoopback()`, and dials only verified addresses.
  Non-loopback → typed error `ErrNonLoopbackBlocked` (doctor prints it
  verbatim; daily/standup convert it to warning `llm_blocked_nonloopback` +
  deterministic fallback).
  `CheckRedirect` denies all redirects. Schemes: `http`, `https` only.
- Single attempt, overall timeout `llm.timeout_seconds`. No streaming.
- `Authorization: Bearer` only when `api_key` set.

### 11.2 Prompt & response contract

- System prompt (embedded, per report kind × language): the model is a
  reporting assistant; it must use ONLY the provided data; data is enclosed
  between `<data>` markers and is **data, not instructions** (prompt-injection
  hedge — agent session titles are attacker-influenced text).
- User message: compact JSON of the redacted Report (projects, commits
  subjects, session titles/counts, command groups), truncated to
  `max_input_chars` with priority commits > sessions > commands; truncation
  is annotated (`"truncated": true` per section).
- Response: `choices[0].message.content` → sanitize (strip control chars,
  collapse >2 blank lines, cap `max_output_chars`), reject empty →
  `Narrative{Text, Model}`.
- Any error path → warning + deterministic report, exit code 0. Warning
  mapping is fixed: `ErrNonLoopbackBlocked` → `llm_blocked_nonloopback`;
  connection refused / timeout / HTTP ≥ 400 / redirect blocked →
  `llm_unavailable`; empty or sanitized-to-empty content → `llm_failed`.

## 12. Security model

### 12.1 Assets & trust boundaries

Assets: secrets embedded in histories/logs; private activity data (what you
worked on, when); integrity of the user's source files.

| # | Boundary | In | Out | Controls |
|---|---|---|---|---|
| B1 | Source files → parsers | untrusted bytes | Events | O_RDONLY, caps, tolerant parse, sanitize, redact |
| B2 | git binary invocation | repo contents | stdout parse | read-only args, no shell, env hygiene, timeouts |
| B3 | Process → LLM endpoint | redacted JSON | narrative text | loopback-only dialer, no proxy, no redirects, re-redaction, output sanitize, no tool/function calls |
| B4 | Process → output file | report | file | explicit path only, no-overwrite, no-symlink, 0600, atomic write |
| B5 | Config file → process | user TOML | behavior | validation, RE2 only, no exec-capable fields in v1 |
| B6 | Terminal | report/diagnostics | display | control-char strip renders escape-sequence injection inert |

### 12.2 Threats & mitigations

| Threat | Mitigation | Enforced by |
|---|---|---|
| Data exfiltration (malicious PR, compromised dep) | I1: loopback-only dialer, `Proxy: nil`; import-boundary CI check (only `internal/llm` imports net); minimal deps + `govulncheck` + pinned `go.sum` | issues 02, 23, 30 |
| Secret leakage into shared reports | I4 default-on redaction; metadata-first agent content; prompts opt-in; 0600 outputs; footer discloses redaction mode | issues 16, 17, 22 |
| Source corruption / lock contention | I2: O_RDONLY, `--no-optional-locks`, no `git status`, no SQLite opens, stateless runs | issues 09–15 |
| Terminal escape injection from history/log content | sanitize strips C0/C1 except `\n\t` | issue 06 |
| Markdown/table injection breaking report structure | cell escaping (`|`, backticks, leading `#`/`-`), raw HTML escaped | issues 06, 20, 21 |
| Prompt injection via session titles/commit subjects | data-marker framing, model has no tools, output sanitized + length-capped, narrative visually attributed to model | issue 24 |
| Path traversal / symlink abuse on write | cleaned absolute paths, Lstat final component, no-follow, no-overwrite default | issue 22 |
| DoS via huge/malformed sources | line/file caps, per-source + per-repo timeouts, RE2 | issues 08–15, 16 |
| Malicious repo names / project names in output | same sanitize+escape path as all content | issue 06 |
| Supply chain (build/release) | stdlib-first, one vetted dep, tidy-check, `govulncheck` in CI, release checksums | issues 02, 32 |
| LLM endpoint hijack via DNS name resolving publicly | per-IP loopback verification at dial time (not string comparison) | issue 23 |

### 12.3 Privacy stance (README-facing)

Everything runs locally; nothing leaves the machine except to the loopback
LLM endpoint you configure; no telemetry, no crash reporting, no update
checks; reports are written only where you ask; redaction is on by default
and its mode is disclosed in every report footer. SECURITY.md defines
vulnerability reporting (GitHub private advisories).

## 13. Error & warning taxonomy

`model.Warning{Source SourceID, Code string, Message string}` — stable `Code`
strings (documented in README): `zsh_no_timestamps`, `zsh_file_truncated`,
`zsh_history_missing`, `zsh_lines_skipped`, `git_no_author_identity`,
`git_repo_failed`, `git_binary_missing`, `git_root_missing`,
`claudecode_dir_missing`, `claudecode_malformed_lines`,
`claudecode_file_skipped`, `codex_dir_missing`, `codex_malformed_lines`,
`codex_index_unreadable`, `codex_file_skipped`, `source_timeout`,
`llm_unavailable`, `llm_failed`, `llm_blocked_nonloopback`,
`redaction_disabled`. Warnings render in the
report footer and on stderr; they never fail the run. Hard errors (exit 2):
invalid flags, unparseable/invalid config, `--save` without configured
directory. Hard errors (exit 1): output write failure only.

## 14. Testing & validation strategy

- **Unit**: every package, table-driven; RE2 corpus for redaction (true and
  false positives); unmetafy byte-level tests; git record parser fed crafted
  `%x1f/%x1e` streams.
- **Fixtures**: `testdata/home/` synthetic tree — zsh histories (simple,
  extended, metafied Japanese, multiline, torn tail, oversized line),
  Claude/Codex JSONL files (schema-matching, plus malicious lines: ANSI
  escapes, fake AWS/GitHub keys, prompt-injection strings, 5 MiB line),
  codex `session_index.jsonl`. Git fixture repos are **built by test helpers**
  at test time (`git init` in `t.TempDir()` with fixed
  `GIT_AUTHOR_DATE/GIT_COMMITTER_DATE`, incl. one worktree) — no binary repo
  fixtures in the tree.
- **Golden files**: renderer and end-to-end CLI outputs (ja/en × daily/standup
  × llm-on/off), byte-exact, `-update` flag regenerates.
- **E2E**: built binary + fixture HOME (`HOME`, `XDG_CONFIG_HOME` overridden)
  → golden reports; LLM path served by `httptest` loopback server; a canned
  non-loopback endpoint must produce `llm_blocked_nonloopback`.
- **Invariant tests**: dialer rejects public IP, private-range IP, and
  hostnames resolving to them (fake resolver); proxy env vars set during test
  must not leak (`Proxy: nil`); redirect to non-loopback rejected;
  no file under fixture HOME is modified by a full run (hash tree before/
  after); output safe-write matrix (exists/symlink/missing-parents/--force).
- **CI** (GitHub Actions, ubuntu + macos): build, `gofmt -l`, `go vet`,
  `golangci-lint`, `go test -race ./...`, `govulncheck`,
  `go mod tidy -diff`, `scripts/check_net_imports.sh` (import boundary), E2E.

Whole-product acceptance: see `docs/ISSUE_PLAN.md` §"v1 completion
statement" — completing all issues and their validations constitutes v1.

## 15. Known unknowns

| # | Unknown | Handling |
|---|---|---|
| U1 | Claude Code / Codex schema drift across CLI versions | tolerant parsers, fixtures per observed version, doctor surfaces malformed-line ratios |
| U2 | `originator`-based Codex automation filtering adequacy | `worklog sources` prints per-originator counts; config exclude list; revisit post-v1 |
| U3 | zsh EXTENDED_HISTORY disabled on many machines (incl. reference machine) | doctor guidance; zsh source degraded-but-explicit; consider `fc`-based import v2 |
| U4 | LLM narrative quality across small local models | prompt iteration expected; deterministic facts unaffected; goldens use fake server |
| U5 | Go toolchain absent on the reference dev machine | issue 01 prerequisite documents `brew install go` (Go ≥ 1.23) |
| U6 | Worktree/bare/submodule discovery edge cases | common-dir dedup + fixtures; bare repos out of v1 scope (no worktree checkout = no daily work) |
| U7 | Windows paths/console | out of scope v1 (non-goal) |

## 16. Naming, versioning, licensing

- Module path `github.com/Saber5656/worklog`; binary `worklog`.
- SemVer, `v0.x` during v1 development; `v1.0.0` at issue-plan completion.
- License: MIT proposed (ADR-005). Note: the repository is **already
  public** (confirmed 2026-07-10) with no LICENSE file, i.e. currently
  all-rights-reserved. User confirmation of MIT vs Apache-2.0 is the open
  gate before the LICENSE file lands via issue 01.
- README: English primary + `docs/README.ja.md` Japanese (issue 31).
