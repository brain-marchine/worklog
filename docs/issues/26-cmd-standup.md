# Title

`worklog standup`: wiring and integration tests

# Summary

Wire the standup pipeline: two-bucket collection via
`timeutil.StandupBuckets`, `aggregate.BuildStandup`, standup narrative
gating, `render.Standup`, shared output path — reusing the 25 harness and
extending the golden matrix.

# Context

Standup is daily's sibling: same providers and output rules, different
ranges (yesterday=previous workday, today=midnight→now) and template. The
"now" injection for the today bucket must be test-controllable.

# Scope

- `internal/cli/standup.go` (replace stub), integration goldens, small
  harness extension for injecting `now`.

# Detailed Requirements

1. `runStandup`: `StandupBuckets(day, now, cfg.Standup.PreviousWorkday)` →
   TWO collector runs (yesterday range, today range) over the same provider
   set (constructed once) → `aggregate.BuildStandup` → optional narrative
   (same gating as 25; skip when both buckets empty) → `render.Standup` →
   `output.Write` with `Kind:"standup"`.
2. `now` comes from a package-level `var nowFunc = time.Now` in
   internal/cli (already used by 07 for default `--date`; if not, introduce
   here) — integration tests pin it. This is the ONLY `time.Now` access
   point in the CLI layer (grep-asserted in test).
3. Today-bucket rule (DESIGN §9.2): `--date` == today(now) → `[midnight,
   now)`; else full historical day — both covered by 04, wired here.
4. stderr/exit/warning behavior identical to 25 (shared helpers, no
   copy-paste divergence — extract `emitWarnings`, `writeOut` helpers into
   `wiring.go` if 25 didn't already).
5. Goldens: ja/en × llm-off for (a) Tuesday standup (yesterday=Monday),
   (b) Monday standup (yesterday=Friday — fixture events placed on a Friday
   date), (c) empty-yesterday case; plus one llm-on (fake server) standup
   proving the blockers "Suggested by local model" subsection renders.
6. Spanning session from the 25 fixture (23:50–00:30) appears in both
   Monday-standup buckets appropriately (asserted in one golden).

# Acceptance Criteria

- [ ] Golden matrix passes cross-platform; Monday case shows Friday date in
      the Yesterday heading.
- [ ] Two collector invocations verified (fake-clock + provider call
      counting via a test provider wrapper in the harness).
- [ ] Both-buckets-empty run: renders placeholders, skips LLM (fake server
      sees zero requests), exit 0.
- [ ] `--save` writes `<date>-standup.md` into the fixture save dir with
      0600.
- [ ] Tree-hash read-only invariant holds for standup runs too.
- [ ] No `time.Now()` outside `nowFunc` in internal/cli (grep test).

# Validation

`go test -race ./internal/cli/ -run 'Integration.*Standup' -v` in PR + ja
Monday golden attached.

# Dependencies

19, 21, 25.

# Non-goals

Blocker auto-detection, "since last standup" custom ranges (v2), posting to
chat tools.

# Design References

- `docs/DESIGN.md` §9.2, §4
