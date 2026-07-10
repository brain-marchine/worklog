# Title

internal/source/jsonlutil: tolerant capped JSONL scanner

# Summary

Implement the shared streaming JSONL reader used by both agent-log providers
(14, 15): line-by-line scanning with a hard line cap, decode-or-skip
semantics, and malformed/oversized counters — so both parsers get identical
robustness behavior from one tested implementation.

# Context

Agent session files are unofficial formats written by live processes: lines
can be huge (embedded base64), torn (concurrent append), or of unknown shape
(schema drift). DESIGN.md I5 requires skip-and-count, never crash. Claude
Code and Codex files share the "JSON object per line" envelope, differing
only in fields — hence one utility.

# Scope

- `internal/source/jsonlutil/jsonlutil.go` + tests + fixtures.

# Detailed Requirements

1. API:

   ```go
   type Stats struct { Lines, Decoded, Malformed, Oversized int }

   // ForEach streams r line by line. For each physical line ≤ maxLineBytes
   // it attempts json.Unmarshal into a fresh map[string]json.RawMessage and
   // calls fn. fn returning false stops the scan early (no error).
   // Oversized lines are consumed fully but never buffered whole.
   func ForEach(ctx context.Context, r io.Reader, maxLineBytes int,
       fn func(line map[string]json.RawMessage) bool) (Stats, error)
   ```

   - Default cap constant `DefaultMaxLineBytes = 4 << 20` (4 MiB, DESIGN
     §7.3/§7.4).
   - Implementation: `bufio.Reader.ReadSlice('\n')` loop; when a line
     exceeds the cap, continue consuming until newline/EOF without
     allocating (count `Oversized`, discard).
   - Empty/whitespace-only lines: counted in `Lines`, not `Malformed`.
   - Invalid JSON / non-object JSON → `Malformed`.
   - `ctx.Err()` checked every 256 lines → returns `ctx.Err()`.
   - Torn final line (no trailing newline): still processed if valid JSON;
     torn mid-JSON counts `Malformed`. Never an error.
   - Returned `error` is non-nil only for read errors from `r` or context
     cancellation — never for content.
2. Field helpers (shared by 14/15, all nil-safe on missing keys):
   - `Str(m, key) (string, bool)`, `Bool(m, key) (bool, bool)`,
     `Time(m, key) (time.Time, bool)` — RFC3339 with/without fractional
     seconds and offset (`time.RFC3339Nano` then `RFC3339` fallback),
   - `Obj(m, key) (map[string]json.RawMessage, bool)` — one nesting step
     (for `payload`/`message`).
3. `MalformedRatio(s Stats) float64` — used by providers for the >20%
   warning rule.
4. No goroutines; allocation-conscious (reuse decode buffer where safe).

# Acceptance Criteria

- [ ] Happy path: 1000-line fixture decodes with `Decoded==1000`.
- [ ] Oversized: fixture with one 5 MiB line between valid lines → that line
      skipped (`Oversized==1`), neighbors decoded; peak memory stays bounded
      (no 5 MiB allocation — asserted via `testing.AllocsPerRun` style bound
      or a 64 KiB read-chunk implementation detail test).
- [ ] Malformed: truncated JSON, `[]` array line, bare string line → each
      counts `Malformed`, scan continues.
- [ ] Torn tail: valid-JSON-no-newline processed; half-written JSON tail
      counted malformed; both without error.
- [ ] Early stop: `fn` returning false stops with partial Stats, nil error.
- [ ] Context cancellation mid-file returns `ctx.Err()`.
- [ ] `Time` helper parses both `2026-07-10T12:34:56.789Z` and
      `2026-07-10T21:34:56+09:00`.
- [ ] `FuzzForEach` (seeded with fixtures) 30s: no panics, Stats counters
      always sum consistently (`Decoded+Malformed+Oversized ≤ Lines`;
      the difference is the count of empty/whitespace-only lines, which
      have no dedicated counter).
- [ ] ≥ 95% coverage; stdlib-only.

# Validation

`go test -race -cover ./internal/source/jsonlutil/` + fuzz output in PR.

# Dependencies

01.

# Non-goals

Schema knowledge of either agent format (14/15), gzip/rotation handling
(not observed in the wild for these files), sanitize/redact.

# Design References

- `docs/DESIGN.md` §7.3, §7.4 (caps + tolerance), §1.2 (I5)
- `docs/research/claude-code-session-format.md`,
  `docs/research/codex-session-format.md` (robustness tables)
