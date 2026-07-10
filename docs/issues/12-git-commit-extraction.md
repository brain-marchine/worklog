# Title

git commit extraction: read-only log invocation and parsing

# Summary

Implement the git `Runner` (safe subprocess execution) and the commit
extraction pipeline: one read-only `git log` per repo with control-char
field separators, `--shortstat` association, author-date precision
filtering, author-email matching, and the gitsrc `source.Provider`
(DESIGN.md §7.2 "Extraction").

# Context

This is the only place in the codebase allowed to spawn subprocesses
(CI-enforced boundary, issue 02). Read-only discipline (invariant I2) and
injection-proof invocation are the security core of this issue.

# Scope

- `internal/source/gitsrc/runner.go` (real `Runner`), `log.go` (invocation +
  parser), `provider.go` (`source.Provider`), tests.

# Detailed Requirements

1. `Runner` (real implementation of the 11-defined interface
   `Run(ctx context.Context, dir string, args ...string) (stdout string,
   err error)`):
   - `dir != ""` → git runs with `--no-optional-locks -C <dir>` prepended;
     `dir == ""` → git runs with `--no-optional-locks` only (no `-C`), used
     for repo-independent invocations like the global
     `git config --get user.email`.
   - `exec.CommandContext` with argument slices only — never a shell string.
   - Env for every invocation: inherited PATH plus `GIT_OPTIONAL_LOCKS=0`,
     `GIT_TERMINAL_PROMPT=0`, `LC_ALL=C`, and `GIT_CONFIG_PARAMETERS`
     removed from the child env.
   - `git` resolved via `exec.LookPath` once; not found → typed
     `ErrGitNotFound`.
   - Per-invocation timeout: caller-supplied ctx (provider uses 10s/repo).
   - Stdout capped at 64 MiB, stderr capped at 64 KiB (both via
     `io.LimitReader`; hitting the stdout cap = error for that repo, not a
     crash). Warning messages use at most the first line of captured
     stderr, truncated to 200 runes (hostile git wrappers with huge stderr
     must not flood reports — I5).
2. Log invocation exactly per DESIGN §7.2:

   ```
   git --no-optional-locks -C <repo> log --all --no-merges
       --since=<rng.Start−48h RFC3339> --until=<rng.End+48h RFC3339>
       --date=iso-strict
       --pretty=format:%H%x1f%an%x1f%ae%x1f%aI%x1f%s%x1e
       --shortstat
   ```

3. Parser:
   - Records split on `0x1e`; within a record: 5 `0x1f` fields; the bytes
     after the subject up to the record end may contain a blank line + one
     shortstat line (` N files changed, M insertions(+), K deletions(-)`,
     any subset of the three clauses) — parse with a tolerant regex;
     absent shortstat ⇒ zeros (empty commits).
   - `%aI` parsed with `time.Parse(time.RFC3339)`; unparseable date ⇒ skip
     commit, count malformed.
   - Precise filter in Go: keep commits whose **author date** ∈ `rng`
     (the ±48h widening exists only because `--since/--until` filter
     committer date).
   - Author filter: case-insensitive exact match of `%ae` against the
     configured author set.
4. Author set resolution (provider construction):
   - `cfg.Authors` non-empty → use as-is (lowercased).
   - Empty → `Run(ctx, "", "config", "--get", "user.email")` once (the
     `dir==""` global form);
     empty/error → provider emits `git_no_author_identity` warning at
     Collect and returns zero events (source disabled for the run,
     DESIGN §7.2).
5. Provider `Collect`: `Discover` (11) → for each repo (sequentially;
   collector-level timeout still applies; per-repo ctx timeout 10s) run
   log+parse → map to Events per DESIGN §7.2 (Kind `commit`, Start=author
   date, Project=repo Name, Ref=hash[:12], Title=subject raw, Meta:
   `files`, `insertions`, `deletions`, `repo_path`). Repo failure →
   `git_repo_failed` warning (path + first stderr line ≤ 200 chars),
   continue with remaining repos.
6. Read-only guard rails: the only git subcommands in the whole package are
   `log`, `rev-parse`, `config --get` — assert with a package test that
   greps the package source for `"status"`, `"fetch"`, `"pull"` etc.
   (deny-list test), and document the rule in the package doc.go.

# Acceptance Criteria

- [ ] Fixture repo (helper-built, fixed `GIT_AUTHOR_DATE`/
      `GIT_COMMITTER_DATE`, two authors): only configured-author commits in
      range become Events; hash/subject/stats fields exact.
- [ ] Author-date vs committer-date divergence case (helper commits with
      committer date outside the range, author date inside, and vice versa)
      filters on author date.
- [ ] Commit subjects containing `|`, backticks, a fake ANSI sequence, and
      Japanese text arrive byte-faithful in `Title` (downstream sanitizes).
- [ ] Empty-commit (no shortstat) parses with zero stats.
- [ ] Merge commits absent (`--no-merges` honored) — fixture includes one.
- [ ] Repo with corrupted `.git` (helper truncates HEAD) → `git_repo_failed`
      warning, other repos still reported.
- [ ] Warning message from a repo whose git invocation emits multi-KB
      stderr is capped to one line ≤ 200 runes (fake Runner or PATH-shimmed
      git script fixture).
- [ ] No author identity anywhere → `git_no_author_identity`, zero events.
- [ ] Read-only proof: SHA-256 over every file under the fixture repos
      (incl. `.git/index`) identical before/after Collect.
- [ ] Deny-list source test passes; boundary script still green (only
      gitsrc imports os/exec).

# Validation

`go test -race -cover ./internal/source/gitsrc/` in PR; run the read-only
hash test 5× (`-count=5`) to catch index-refresh flakes.

# Dependencies

03, 04, 11.

# Non-goals

Uncommitted changes (v1 non-goal, ADR-003), branch attribution per commit,
remote operations of any kind, go-git migration (ADR-003 alternative).

# Design References

- `docs/DESIGN.md` §7.2, §12.1 (B2), §13
- `docs/decisions/ADR-003-read-only-sources-and-stateless-runs.md`
