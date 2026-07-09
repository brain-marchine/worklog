# Research: zsh history file format

Status: verified against a live macOS environment (zsh 5.9, macOS 15) on 2026-07-10, plus zsh source semantics (`Src/hist.c`). No user data is reproduced here; only structure.

## File location

- Default: `~/.zsh_history` (macOS default shell setup).
- Overridable via `HISTFILE` environment variable / zsh option.
- Resolution order for worklog: explicit config value → `$HISTFILE` (if set) → `~/.zsh_history`.

## Two on-disk formats

### 1. Simple format (default when `EXTENDED_HISTORY` is unset)

One entry per line, the raw command only:

```
pwd
brew install --cask something
```

**No timestamp is stored.** Date-based filtering is impossible for these entries.
Observed: the reference machine uses this format (0 of 165 lines matched the
extended pattern). This is a mainstream configuration and must be handled
gracefully: the zsh source must yield zero events plus a structured warning,
and `worklog doctor` must detect it and print instructions for enabling
`EXTENDED_HISTORY` + `INC_APPEND_HISTORY`.

### 2. Extended format (`EXTENDED_HISTORY` set — e.g. by oh-my-zsh default)

```
: <start_epoch>:<duration_seconds>;<command>
```

- Literal prefix `": "` (colon, space), epoch seconds, `:`, duration in
  seconds (integer, `0` when unknown), `;`, then the command text.
- Regex for the entry header: `^: (\d{10,}):(\d+);(.*)$` (epoch may exceed 10
  digits after year 2286; do not hard-code 10).
- Duration is the elapsed wall time of the command (written when the next
  prompt is drawn). Duration may be missing/0 for the last entry of a session.

## Multi-line entries

A command containing embedded newlines is stored with each internal newline
escaped as `\` + newline. A physical line ending in a single backslash
continues into the next physical line. Parser rule: while a physical line ends
with an odd number of trailing backslashes, strip the final backslash, append
`\n`, and consume the following physical line as a continuation. A new entry
in extended format always begins with `": "`; that prefix on a fresh physical
line also terminates any malformed continuation run.

## Metafication (critical, easy to miss)

zsh does not write raw bytes ≥ 0x80 to the history file. Any byte `b` in the
range `0x80..0xFF` (and a small set of special bytes) is stored as the two
bytes `0x83, b ^ 0x20` (`Meta` marker + XOR 0x20). Multi-byte UTF-8 text (e.g.
Japanese) therefore appears corrupted unless unmetafied.

Unmetafy algorithm (from zsh `Src/utils.c: unmetafy`):

```
out = []
i = 0
while i < len(in):
    if in[i] == 0x83 and i+1 < len(in):
        out.append(in[i+1] ^ 0x20)
        i += 2
    else:
        out.append(in[i])
        i += 1
```

A trailing lone `0x83` at end of input is dropped. After unmetafying, the
result should be validated as UTF-8; invalid sequences are replaced with
U+FFFD rather than rejected.

## Practical hazards for a parser

| Hazard | Rule |
|---|---|
| Secrets in commands (`export TOKEN=...`, `curl -H 'Authorization: ...'`) | Redaction engine is mandatory downstream; parser must not log raw lines |
| Very long lines (pasted blobs) | Cap physical line length (default 64 KiB); skip oversized entries with a counted warning |
| Very large files | Stream with `bufio`; hard cap on bytes read (default 128 MiB) with warning when truncated (read from the tail is NOT possible with a forward scanner; cap = stop and warn) |
| Concurrent writes by live shells (`INC_APPEND_HISTORY`, `SHARE_HISTORY`) | Open read-only (`O_RDONLY`); never lock; tolerate a torn final line (treat as malformed, skip) |
| Non-UTF-8 after unmetafy | Replace invalid bytes with U+FFFD |
| Timestamps not monotonic (merged histories) | Do not assume ordering; filter each entry independently by range |
| `HIST_IGNORE_SPACE` users hide sensitive commands | Out of scope — absent entries simply do not appear |

## Duplicate handling

`setopt HIST_IGNORE_DUPS` etc. change what zsh writes, not the file format.
worklog performs its own consecutive-duplicate collapse at aggregation time,
not at parse time.

## What worklog v1 does NOT attempt

- Reading `fc -l` output from live shells (would require spawning zsh).
- Writing to or rotating the history file (read-only guarantee).
- bash/fish history formats (v2 candidates; the Provider interface must not
  assume zsh specifics).
