# Title

internal/aggregate: sanitize/redact stage and Report assembly

# Summary

Implement the pipeline stage that turns raw collected Events into the final
`Report` tree: apply sanitize + redact to every event (the single
enforcement point of invariants I4/I5 for report content), normalize project
names, group and sort everything per DESIGN.md §6.2, §9.1, §9.3.

# Context

Parsers deliberately emit raw content (asserted by their tests); this stage
is where hygiene is centrally enforced so no code path can reach the
renderer or LLM with unsanitized/unredacted text. It also owns the grouping
semantics that make reports readable (command grouping, project ordering,
totals).

# Scope

- `internal/aggregate/aggregate.go`, `project.go`, `commands.go`, tests.

# Detailed Requirements

1. Entry point:

   ```go
   type Options struct {
       Kind        model.ReportKind
       Date        timeutil.Day
       Range       timeutil.Range
       Lang        string
       Redactor    *redact.Redactor
       GitRoots    []string   // expanded, for project normalization
       ExplicitRepos []string
       Version     string     // GenerationMeta
       SourcesUsed []model.SourceID
       LLMModel    string     // "" until 24 fills narrative
       TopCommands int        // default 20
   }
   func Build(events []model.Event, warnings []model.Warning, o Options) *model.Report
   ```

2. Stage order (fixed): dedup sessions (`model.DedupSessions`) → per event:
   `sanitize.Line(Title, 200)`, `sanitize.Cap(Clean(Body), 4000)`,
   `sanitize.Line(Project, 300)`, sanitize each Meta value (`Line(v, 500)`)
   → `redact.RedactEvent` (which also covers the Project field — extend
   16's helper contract accordingly: Project is redacted like Title) →
   project normalization → grouping. Project names are thereby
   sanitized+redacted BEFORE they become headings/keys; Markdown escaping
   of project names remains the renderer's job (20/21).
3. Project normalization (DESIGN §6.2): for `agent-session` events whose
   raw Project (cwd) equals or is a subpath of `<root>/<repo>` for any
   configured git root (or matches an explicit repo path), the project key
   is `<repo>` (first path element under the root). A cwd equal to a root
   itself → key = base name of cwd. Otherwise: cleaned absolute path with
   home directory abbreviated to `~` (display-safe). Commit events already
   carry repo-name projects (12). Command events keep `Project == ""`.
4. Grouping:
   - `ProjectActivity` per distinct project key: commits (map Event →
     `model.Commit`: Repo=Project, Hash=Ref, Subject=Title, When=Start,
     stats from Meta ints), sessions (Event → `model.AgentSession`:
     Agent=Meta["agent"], Title, Ref, Start, End, counts from Meta ints).
   - `ShellActivity` from command events: consecutive-duplicate collapse
     (same Title adjacent after sort by Start) → group by head per DESIGN
     §9.3 (first token; two tokens when first ∈ the fixed multi-tool set
     {git,npm,pnpm,yarn,go,cargo,docker,kubectl,make,brew,gh,uv,pip});
     per group: Count, First, Last, up to 3 example commands
     (already-redacted full titles, deduped, first-seen order). Keep top
     `TopCommands` groups by (Count desc, Head asc); `Total` = command
      count before top-N truncation.
   - Totals per DESIGN §9.3 incl. SpanStart/SpanEnd = min/max event
     Start/End (End=zero treated as Start).
5. Sorting: delegate to `model.Sort*` helpers everywhere; output must be
   deterministic under input permutation.
6. `GenerationMeta`: Version, SourcesUsed (sorted), LLMModel (as passed),
   RedactionMode from `Redactor.Enabled()` (`"on"`/`"off"`).
7. Warnings: pass through (sorted by model rules), plus append
   `redaction_disabled` warning when `!Redactor.Enabled()`.
8. Standup assembly is issue 19; `Build` handles the single-range case and
   exposes the internals 19 needs (grouping funcs exported within the
   package, not the module).

# Acceptance Criteria

- [ ] Layering proof: input Event with ANSI escape + fake `ghp_` token in
      Title → Report contains neither (sanitized AND `[REDACTED:github-token]`
      present).
- [ ] Malicious project name (raw cwd containing an ANSI escape and a fake
      token) arrives in the Report sanitized and redacted.
- [ ] Project normalization table: cwd `~/dev/foo/sub/dir` with root
      `~/dev` → `foo`; cwd `~/dev` → `dev`; cwd `~/elsewhere/x` →
      `~/elsewhere/x`; explicit repo path match; worktree-style cwd
      `~/dev/foo/.worktrees/bar` → `foo`.
- [ ] Command grouping: `git commit`/`git push` distinct heads; `ls` single
      token; consecutive duplicates collapsed before counting; top-N
      truncation with `Total` preserving the full count; ≤ 3 examples.
- [ ] Totals exact on a crafted 3-project fixture (numbers hand-computed in
      the test).
- [ ] Determinism: shuffled input events (50 permutations) → byte-identical
      JSON-marshaled Report.
- [ ] `redaction_disabled` warning appears exactly when redactor is off.
- [ ] Empty input → Report with zero totals, empty slices (not nil — JSON
      `[]`), no panic.
- [ ] ≥ 90% coverage.

# Validation

`go test -race -cover ./internal/aggregate/` in PR.

# Dependencies

03, 04, 06, 16, 17 (the built-in ruleset must exist for the default-on
redaction path this stage enforces).

# Non-goals

Standup buckets (19), rendering, LLM narrative injection (24 sets
`Report.Narrative`), command→project attribution heuristics (v2).

# Design References

- `docs/DESIGN.md` §3.1 (stage order), §6.2 (normalization), §9.1, §9.3
