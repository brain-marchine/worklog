# Title

`worklog daily`: end-to-end wiring and integration tests

# Summary

Wire the full daily pipeline into the CLI stub from 07 — providers →
collector → aggregate → optional LLM narrative → render → output — and
build the fixture-HOME integration test harness with golden outputs that
later issues (26, 30) reuse.

# Context

Every library piece exists by now; this issue is deliberately "plumbing
plus the integration harness": construct providers from config, honor the
run-scoped flags (`--source`, `--no-llm`, `--redact`, `--out/--save/
--force`), and prove the whole chain against a synthetic HOME.

# Scope

- `internal/cli/daily.go` (replace stub), `internal/cli/wiring.go`
  (shared provider construction, reused by 26/28/29),
  `internal/cli/integration_test.go`, `testdata/home/` fixture tree
  (zsh histories, `.claude/projects`, `.codex/sessions` + index, config),
  test helper to build git fixture repos into the fixture HOME.

# Detailed Requirements

1. `wiring.go`: `buildProviders(cfg *config.Config, only []model.SourceID)
   []source.Provider` — constructs the four providers in the fixed order
   zsh, git, claude-code, codex, filtered by `sources.enabled` and then by
   `only` (the parsed `--source` values; nil/empty = no extra filter) via
   `source.FilterByIDs`.
2. `runDaily` sequence: resolve Day/Range (04, config tz) → collect
   (08, per-source timeout 30s) → `aggregate.Build` (18) with Options
   filled from config/flags/version → if LLM gated on (config enabled,
   no `--no-llm`, report non-empty): `llm.New` + `llm.Narrate` (24),
   append returned warnings → `render.Daily` (20) → `output.Write` (22).
3. Behavior details: warnings ALSO stream to stderr as
   `warning: [source] code: message` lines (in sorted order, before the
   report hits stdout — DESIGN §4/§13); when a file was written, print
   `wrote <path>` to stderr; empty report renders (exit 0) per §9.1;
   output.Write errors → stderr + exit 1; `--redact off` banner comes from
   aggregate warning `redaction_disabled` (renderer footer + stderr line —
   no duplicate custom banner).
4. Fixture HOME (checked-in, synthetic, documented in
   `testdata/home/README.md`): extended-format zsh history with entries on
   two dates incl. a fake `ghp_…` token and a Japanese command; claude
   project with 2 sessions (one with summary line, one midnight-spanning,
   sidechain lines, one ANSI-escape title); codex day-sharded sessions
   (one excluded-originator, index file with thread names); config.toml
   pointing every path INTO the fixture home (no real `~` access in tests:
   `HOME` and `XDG_CONFIG_HOME` env-pinned by the harness). Git repos:
   built by the helper at test setup into `home/dev/{alpha,beta}` with
   fixed dates/authors + one worktree of alpha (deterministic hashes NOT
   required: goldens normalize hashes via a `sed`-equivalent replacing
   `[0-9a-f]{12}` in the commits column with `HASH………` before comparison —
   implement as a normalization func in the test).
5. Integration golden matrix (byte-exact after hash normalization):
   ja/en × (llm-off via `--no-llm`, llm-on via `httptest` fake server —
   the harness writes a fixture config with `llm.enabled = true`,
   `model = "fake-model"`, and `endpoint` pointing at the fake server;
   without this the default `enabled=false` would skip the LLM) × stdout —
   4 goldens; plus `--out dir` variant asserting file content equals stdout
   variant and `0600` perms; plus `--source git` subset run; plus
   `--redact off` run (token visible — proving the flag) and default run
   (token masked — proving the default).
6. Read-only invariant harness hook: helper `hashTree(dir) map[string]string`
   run before/after the full-matrix runs over the fixture HOME asserting
   zero changes except the explicit `--out` target dir (30 reuses this
   helper — export it within the test package via `export_test.go`
   pattern).
7. `cli.Main` remains the only entry (tests drive it with args + captured
   stdio; no subprocess needed except where noted in 30).

# Acceptance Criteria

- [ ] All goldens pass on macOS+Linux CI; `-update` regenerates.
- [ ] Fake-token masking asserted in default run; visible in
      `--redact off` run; stderr carries the `redaction_disabled` warning
      line in the latter.
- [ ] LLM-on golden contains the fake narrative + footer `LLM: fake-model`;
      llm-off footer says `deterministic`; fake server saw exactly one
      request (count asserted).
- [ ] LLM server down (fake server closed) → report still renders, warning
      `llm_unavailable` in footer+stderr, exit 0.
- [ ] `--source git` run contains only git content (no zsh/agent sections).
- [ ] Tree-hash invariant holds across the full matrix.
- [ ] Exit codes: successful stdout run 0; `--out` onto existing file
      without `--force` → 1 with `ErrExists` message.
- [ ] `wiring.go` is the single provider-construction point (grep: no other
      file constructs providers).

# Validation

`go test -race ./internal/cli/ -run Integration -v` output + one golden
attached in PR. Manual smoke on the real machine (optional):
`worklog daily --no-llm` against real HOME, output eyeballed — NOT asserted
(privacy: do not paste real output into the PR).

# Dependencies

07, 10, 12, 14, 15, 18, 20, 22, 24.

# Non-goals

standup (26), doctor/sources (28/29), performance tuning, shell completion.

# Design References

- `docs/DESIGN.md` §3.1, §4, §9.1, §13, §14 (fixtures/goldens/E2E)
