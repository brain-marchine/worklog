# Title

Standup derivation: workday logic, buckets, blockers

# Summary

Implement standup report assembly: collect over two ranges (yesterday =
previous workday, today = midnight→now), build the two-bucket
`StandupData`, and the blockers placeholder — per DESIGN.md §9.2.

# Context

`daily` is one range; `standup` is two. The bucket semantics (Monday looks
back to Friday; retro-generation for past dates) live in timeutil (04); this
issue wires them into aggregation so the standup command (26) only renders.

# Scope

- `internal/aggregate/standup.go` + tests.

# Detailed Requirements

1. Entry point:

   ```go
   type StandupInput struct {
       YesterdayEvents []model.Event
       TodayEvents     []model.Event
       Warnings        []model.Warning
       YesterdayRange  timeutil.Range // for display clamping
       TodayRange      timeutil.Range // for display clamping
       YesterdayDay    timeutil.Day
   }
   func BuildStandup(in StandupInput, o Options) *model.Report
   ```

   - Produces `Report{Kind: "standup"}` whose `Standup` field carries:
     `YesterdayDate` (string), `Yesterday`/`Today` `[]ProjectActivity`,
     `YesterdayShell`/`TodayShell`, `YesterdayTotals`/`TodayTotals`.
   - Reuses `Build`'s internal stages (sanitize→redact→normalize→group) on
     each bucket independently; warnings merged once (dedup identical
     (Source, Code, Message) triples).
   - Top-level `Projects`/`Shell`/`Totals` on the Report are set from the
     **yesterday** bucket (the primary content of a standup; renderer uses
     `Standup.*` fields explicitly, but tools reading the generic fields see
     the meaningful bucket).
2. Caller contract (command 26 does the collection): yesterday events come
   from a Collect over `StandupBuckets().yesterday`, today events over
   `.today`, and those same two Ranges are passed into `StandupInput` —
   this function does not collect. Document in the function comment.
3. Blockers: v1 renders a placeholder (the renderer's job, 21); this issue
   only guarantees `StandupData` exists even when both buckets are empty
   (never nil when Kind==standup).
4. Session spanning both buckets (e.g. a session running 23:30–00:30)
   appears in both buckets — this falls out of per-bucket collection; the
   displayed Start/End of each bucket's copy is clamped to that bucket's
   Range from `StandupInput` (`Start = max(Start, rng.Start)`,
   `End = min(End, rng.End)`; zero End treated as Start). Assert rather
   than "fix" the double appearance (documented behavior).

# Acceptance Criteria

- [ ] Both-buckets fixture: distinct events in each bucket land in the
      right `Standup` fields with correct totals.
- [ ] Warning dedup: same warning from both collects appears once.
- [ ] Empty buckets → non-nil `StandupData`, zero totals, no panic.
- [ ] Spanning-session fixture appears in both buckets (clamped) —
      documented-behavior test.
- [ ] Determinism under permutation (same 50-shuffle test pattern as 18).
- [ ] ≥ 90% coverage.

# Validation

`go test -race -cover ./internal/aggregate/` in PR.

# Dependencies

04, 18.

# Non-goals

Rendering (21), collection/wiring (26), automatic blocker detection (v1
non-goal; DESIGN §2.2).

# Design References

- `docs/DESIGN.md` §9.2
